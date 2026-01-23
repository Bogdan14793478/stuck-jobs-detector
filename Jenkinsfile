// Функция для парсинга JSON (должна быть вне pipeline блока)
@NonCPS
def parseJson(String json) {
    try {
        def result = new groovy.json.JsonSlurper().parseText(json)
        // Преобразуем LazyMap в обычный Map для сериализации в Jenkins
        if (result instanceof Map) {
            def map = [:]
            result.each { key, value ->
                if (value instanceof Map) {
                    map[key] = convertToMap(value)
                } else if (value instanceof List) {
                    map[key] = value.collect { item ->
                        item instanceof Map ? convertToMap(item) : item
                    }
                } else {
                    map[key] = value
                }
            }
            return map
        }
        return result
    } catch (Exception e) {
        throw new Exception("JSON parsing failed: ${e.message}")
    }
}

// Вспомогательная функция для рекурсивного преобразования LazyMap в Map
@NonCPS
def convertToMap(obj) {
    if (obj instanceof Map) {
        def map = [:]
        obj.each { key, value ->
            if (value instanceof Map) {
                map[key] = convertToMap(value)
            } else if (value instanceof List) {
                map[key] = value.collect { item ->
                    item instanceof Map ? convertToMap(item) : item
                }
            } else {
                map[key] = value
            }
        }
        return map
    }
    return obj
}

pipeline {
    agent any
    
    parameters {
        string(
            name: 'STUCK_THRESHOLD_MINUTES',
            defaultValue: '30',
            description: 'Час в хвилинах, після якого джоба вважається завислою'
        )
        booleanParam(
            name: 'AUTO_CANCEL',
            defaultValue: false,
            description: 'Автоматично скасовувати завислі джоби'
        )
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Detect Stuck Jobs') {
            steps {
                script {
                    echo "=== Виявлення завислих джобів ==="
                    echo "Time: ${new Date()}"
                    echo "Stuck Threshold: ${params.STUCK_THRESHOLD_MINUTES} minutes"
                    echo "Auto Cancel: ${params.AUTO_CANCEL}"
                    echo ""
                    
                    // Получаем информацию о Jenkins через REST API
                    def jenkinsUrl = null
                    // Преобразуем строковый параметр в число (безопасный способ для sandbox)
                    def stuckThresholdMinutes = 30 // default
                    try {
                        stuckThresholdMinutes = params.STUCK_THRESHOLD_MINUTES as Integer
                    } catch (Exception e) {
                        echo "⚠️  Warning: Invalid threshold value, using default: 30 minutes"
                        stuckThresholdMinutes = 30
                    }
                    def stuckThresholdMs = stuckThresholdMinutes * 60 * 1000 // Конвертируем в миллисекунды
                    def currentTime = System.currentTimeMillis()
                    
                    // Пробуем определить URL Jenkins
                    def urlsToTry = []
                    
                    if (env.JENKINS_URL) {
                        urlsToTry.add(env.JENKINS_URL)
                        echo "Added JENKINS_URL from env: ${env.JENKINS_URL}"
                    }
                    
                    urlsToTry.addAll([
                        'http://192.168.64.1:8080',
                        'http://jenkins:8080',
                        'http://192.168.97.2:8080',
                        'http://localhost:8080'
                    ])
                    
                    echo "URLs to try: ${urlsToTry}"
                    echo ""
                    
                    // Пробуем подключиться к каждому URL
                    for (url in urlsToTry) {
                        echo "Trying URL: ${url}"
                        
                        def result = sh(
                            script: """
                                curl -s --connect-timeout 5 --max-time 10 -u admin:admin123 '${url}/api/json' 2>&1 || echo "CURL_ERROR"
                            """,
                            returnStdout: true
                        ).trim()
                        
                        if (result && result != "CURL_ERROR" && result.startsWith("{") && !result.contains("curl:") && !result.contains("Could not resolve") && !result.contains("Connection refused") && !result.contains("timeout")) {
                            try {
                                def testParse = parseJson(result)
                                jenkinsUrl = url
                                echo "✅ Successfully connected to Jenkins at: ${jenkinsUrl}"
                                break
                            } catch (Exception e) {
                                echo "❌ Invalid JSON response from: ${url}"
                            }
                        } else {
                            echo "❌ Failed to connect to: ${url}"
                        }
                        echo ""
                    }
                    
                    if (!jenkinsUrl) {
                        error("❌ ERROR: Failed to connect to Jenkins API from any URL")
                    }
                    
                    echo "=========================================="
                    echo "=== Stuck Jobs Detection ==="
                    echo "=========================================="
                    echo ""
                    
                    // Получаем информацию о всех джобах
                    // Используем простой запрос без сложного tree параметра
                    def jobsInfo = sh(
                        script: """
                            curl -s --connect-timeout 5 --max-time 10 -u admin:admin123 '${jenkinsUrl}/api/json' 2>&1 || echo ""
                        """,
                        returnStdout: true
                    ).trim()
                    
                    if (!jobsInfo || !jobsInfo.startsWith("{")) {
                        error("❌ ERROR: Failed to get jobs information from Jenkins API")
                    }
                    
                    def stuckJobs = []
                    def buildingJobs = []
                    def queuedJobs = []
                    def jobsList = []
                    
                    // Парсим список джоб
                    def jobs = null
                    try {
                        jobs = parseJson(jobsInfo)
                    } catch (Exception e) {
                        error("❌ ERROR: Failed to parse jobs JSON: ${e.message}")
                    }
                    
                    if (jobs && jobs.jobs) {
                        // Безопасно извлекаем список джоб
                        try {
                            if (jobs.jobs instanceof List) {
                                jobsList = jobs.jobs
                            } else {
                                echo "⚠️  Warning: jobs.jobs is not a List"
                                jobsList = []
                            }
                        } catch (Exception e) {
                            echo "⚠️  Warning: Could not extract jobs list: ${e.message}"
                            jobsList = []
                        }
                    } else {
                        echo "⚠️  Warning: No jobs found in response"
                        jobsList = []
                    }
                    
                    echo "Checking ${jobsList.size()} job(s)..."
                    echo ""
                    
                    // Проверяем каждую джобу
                    for (job in jobsList) {
                        def jobName = 'Unknown'
                        def jobUrlRaw = ''
                        def jobClass = ''
                        
                        try {
                            // Безопасно извлекаем имя и URL джобы из LazyMap
                            // Используем прямой доступ с обработкой ошибок
                            try {
                                jobName = job.name ?: 'Unknown'
                            } catch (Exception e) {
                                jobName = 'Unknown'
                            }
                            
                            try {
                                jobUrlRaw = job.url ?: ''
                            } catch (Exception e) {
                                jobUrlRaw = ''
                            }
                            
                            try {
                                jobClass = job._class ?: ''
                            } catch (Exception e) {
                                jobClass = ''
                            }
                        } catch (Exception e) {
                            def errorMsg = e.toString()
                            if (errorMsg.contains("LazyMap")) {
                                echo "⚠️  Warning: Could not extract job name/url (JSON parsing error)"
                            } else {
                                echo "⚠️  Warning: Could not extract job name/url: ${errorMsg}"
                            }
                            continue
                        }
                        
                        // Пропускаем папки (folders) - они не имеют билдов
                        if (jobClass.contains("Folder") || jobClass.contains("folder")) {
                            echo "ℹ️  Skipping folder: ${jobName}"
                            continue
                        }
                        
                        // Нормализуем URL - убираем полный URL, если он есть
                        def jobUrl = jobUrlRaw
                        if (jobUrlRaw.startsWith("http://") || jobUrlRaw.startsWith("https://")) {
                            // Извлекаем относительный путь из полного URL
                            def urlParts = jobUrlRaw.replaceFirst(jenkinsUrl, "")
                            jobUrl = urlParts ?: jobUrlRaw
                        }
                        // Убеждаемся, что URL начинается с /
                        if (!jobUrl.startsWith("/")) {
                            jobUrl = "/" + jobUrl
                        }
                        // Убираем завершающий / если есть
                        if (jobUrl.endsWith("/")) {
                            jobUrl = jobUrl.substring(0, jobUrl.length() - 1)
                        }
                        
                        // Получаем детальную информацию о джобе
                        try {
                            def apiUrl = "${jenkinsUrl}${jobUrl}/api/json?tree=lastBuild[number,timestamp,duration,building,result],builds[number,timestamp,duration,building,result]"
                            
                            // Отладочный вывод URL перед запросом
                            echo "--- DEBUG: Requesting job details for '${jobName}' ---"
                            echo "URL: ${apiUrl}"
                            
                            def jobDetailInfo = sh(
                                script: """
                                    curl -s --connect-timeout 5 --max-time 10 -u admin:admin123 '${apiUrl}' 2>&1 || echo "CURL_ERROR"
                                """,
                                returnStdout: true
                            ).trim()
                            
                            // Отладочный вывод JSON (всегда, даже если пустой)
                            echo "--- DEBUG: JSON response for job '${jobName}' ---"
                            echo "Response length: ${jobDetailInfo.length()}"
                            if (jobDetailInfo && jobDetailInfo != "CURL_ERROR") {
                                if (jobDetailInfo.startsWith("{")) {
                                    def jsonPreview = jobDetailInfo.length() > 1000 ? jobDetailInfo.substring(0, 1000) + "..." : jobDetailInfo
                                    echo jsonPreview
                                } else {
                                    echo "Response is not JSON: ${jobDetailInfo}"
                                }
                            } else {
                                echo "Response is empty or curl failed!"
                                // Пропускаем эту джобу, если ответ пустой
                                echo "⚠️  Warning: Empty response for job '${jobName}', skipping..."
                                continue
                            }
                            echo "--- END DEBUG ---"
                            
                            if (jobDetailInfo && jobDetailInfo.startsWith("{")) {
                                
                                def jobDetail = null
                                try {
                                    // Парсим JSON с обработкой ошибок
                                    jobDetail = parseJson(jobDetailInfo)
                                    
                                    // Проверяем, что парсинг прошел успешно
                                    if (jobDetail == null) {
                                        echo "⚠️  Warning: Parsed JSON is null for job '${jobName}'"
                                        continue
                                    }
                                } catch (Exception e) {
                                    def errorMsg = e.toString()
                                    echo "--- DEBUG: Exception details ---"
                                    echo "Exception type: ${e.getClass().getName()}"
                                    echo "Exception message: ${errorMsg}"
                                    echo "--- END DEBUG ---"
                                    // Избегаем вывода LazyMap в сообщениях об ошибках
                                    if (errorMsg.contains("LazyMap") || errorMsg.contains("groovy.json")) {
                                        echo "⚠️  Warning: Failed to parse job detail JSON for '${jobName}' (parsing error)"
                                    } else {
                                        echo "⚠️  Warning: Failed to parse job detail JSON for '${jobName}': ${errorMsg}"
                                    }
                                    continue
                                }
                                
                                if (!jobDetail) {
                                    continue
                                }
                                
                                // Проверяем, что это действительно объект, а не ошибка
                                try {
                                    // Пробуем безопасно проверить доступ к объекту
                                    // Используем простую проверку без вызова toString(), который может вызвать ошибку
                                    if (jobDetail == null) {
                                        echo "⚠️  Warning: Invalid job detail object for '${jobName}' (null)"
                                        continue
                                    }
                                } catch (Exception e) {
                                    // Если не можем получить доступ к объекту, пропускаем эту джобу
                                    def errorMsg = e.toString()
                                    if (errorMsg.contains("LazyMap") || errorMsg.contains("groovy.json")) {
                                        echo "⚠️  Warning: Cannot access job detail object for '${jobName}' (parsing error)"
                                    } else {
                                        echo "⚠️  Warning: Cannot access job detail object for '${jobName}'"
                                    }
                                    continue
                                }
                                    
                                    // Безопасно извлекаем lastBuild из LazyMap
                                    def lastBuild = null
                                    try {
                                        // Используем прямой доступ с обработкой ошибок
                                        lastBuild = jobDetail.lastBuild
                                    } catch (MissingPropertyException e) {
                                        // lastBuild отсутствует, это нормально для джоб без билдов
                                    } catch (Exception e) {
                                        // Другие ошибки доступа к lastBuild
                                        def errorMsg = e.toString()
                                        if (!errorMsg.contains("LazyMap") && !errorMsg.contains("MissingPropertyException")) {
                                            // Тихо игнорируем ошибки доступа к lastBuild
                                        }
                                    }
                                    
                                    // Проверяем последний билд
                                    if (lastBuild != null) {
                                        def isBuilding = false
                                        def buildNumber = 0
                                        def buildTimestamp = 0
                                        
                                        try {
                                            // Безопасно извлекаем значения из LazyMap через прямой доступ
                                            try {
                                                def buildingValue = lastBuild.building
                                                if (buildingValue != null) {
                                                    isBuilding = (buildingValue == true) ? true : false
                                                }
                                            } catch (Exception e) {
                                                // Игнорируем ошибки доступа к building
                                            }
                                            
                                            try {
                                                def numberValue = lastBuild.number
                                                if (numberValue != null) {
                                                    buildNumber = numberValue instanceof Number ? numberValue : 0
                                                }
                                            } catch (Exception e) {
                                                // Игнорируем ошибки доступа к number
                                            }
                                            
                                            try {
                                                def timestampValue = lastBuild.timestamp
                                                if (timestampValue != null) {
                                                    buildTimestamp = timestampValue instanceof Number ? timestampValue : 0
                                                }
                                            } catch (Exception e) {
                                                // Игнорируем ошибки доступа к timestamp
                                            }
                                        } catch (Exception e) {
                                            def errorMsg = e.toString()
                                            if (!errorMsg.contains("LazyMap")) {
                                                echo "⚠️  Warning: Could not parse lastBuild fields for job '${jobName}': ${errorMsg}"
                                            }
                                            // Продолжаем, не прерываем обработку
                                        }
                                        
                                        if (isBuilding && buildTimestamp > 0) {
                                            def buildAge = currentTime - buildTimestamp
                                            
                                            if (buildAge > stuckThresholdMs) {
                                                def stuckMinutes = buildAge / (60.0 * 1000.0)
                                                def stuckHours = stuckMinutes / 60.0
                                                
                                                stuckJobs.add([
                                                    name: jobName,
                                                    url: jobUrl,
                                                    buildNumber: buildNumber,
                                                    stuckMinutes: stuckMinutes,
                                                    stuckHours: stuckHours,
                                                    buildTimestamp: buildTimestamp
                                                ])
                                                
                                                echo "🔴 STUCK JOB FOUND: ${jobName}"
                                                echo "   Build: #${buildNumber}"
                                                echo "   Stuck for: ${String.format("%.1f", stuckMinutes as Float)} minutes (${String.format("%.2f", stuckHours as Float)} hours)"
                                                echo "   URL: ${jenkinsUrl}${jobUrl}/${buildNumber}/"
                                                echo ""
                                            } else {
                                                def ageMinutes = buildAge / (60.0 * 1000.0)
                                                buildingJobs.add([
                                                    name: jobName,
                                                    buildNumber: buildNumber,
                                                    ageMinutes: ageMinutes
                                                ])
                                            }
                                        }
                                    }
                                    
                                    // Проверяем все активные билды
                                    def builds = []
                                    try {
                                        // Используем прямой доступ с обработкой ошибок
                                        def buildsValue = jobDetail.builds
                                        if (buildsValue != null && buildsValue instanceof List) {
                                            builds = buildsValue
                                        }
                                    } catch (MissingPropertyException e) {
                                        // builds отсутствует, это нормально
                                    } catch (Exception e) {
                                        // Другие ошибки доступа к builds
                                        def errorMsg = e.toString()
                                        if (!errorMsg.contains("LazyMap") && !errorMsg.contains("MissingPropertyException")) {
                                            // Тихо игнорируем ошибки доступа к builds
                                        }
                                    }
                                    
                                    for (build in builds) {
                                        try {
                                            def isBuildingBuild = false
                                            def buildNumberBuild = 0
                                            def buildTimestampBuild = 0
                                            
                                            try {
                                                // Безопасно извлекаем значения из LazyMap через прямой доступ
                                                try {
                                                    def buildingValue = build.building
                                                    if (buildingValue != null) {
                                                        isBuildingBuild = (buildingValue == true) ? true : false
                                                    }
                                                } catch (Exception e) {
                                                    // Игнорируем ошибки доступа к building
                                                }
                                                
                                                try {
                                                    def numberValue = build.number
                                                    if (numberValue != null) {
                                                        buildNumberBuild = numberValue instanceof Number ? numberValue : 0
                                                    }
                                                } catch (Exception e) {
                                                    // Игнорируем ошибки доступа к number
                                                }
                                                
                                                try {
                                                    def timestampValue = build.timestamp
                                                    if (timestampValue != null) {
                                                        buildTimestampBuild = timestampValue instanceof Number ? timestampValue : 0
                                                    }
                                                } catch (Exception e) {
                                                    // Игнорируем ошибки доступа к timestamp
                                                }
                                            } catch (Exception e) {
                                                // Пропускаем этот билд
                                                continue
                                            }
                                            
                                            if (isBuildingBuild && buildTimestampBuild > 0) {
                                                def buildAge = currentTime - buildTimestampBuild
                                                
                                                if (buildAge > stuckThresholdMs) {
                                                    def stuckMinutes = buildAge / (60.0 * 1000.0)
                                                    def stuckHours = stuckMinutes / 60.0
                                                    
                                                    // Проверяем, не добавили ли мы уже эту джобу
                                                    def alreadyAdded = false
                                                    try {
                                                        alreadyAdded = stuckJobs.find { it.name == jobName && it.buildNumber == buildNumberBuild } != null
                                                    } catch (Exception e) {
                                                        // Игнорируем ошибки поиска
                                                    }
                                                    
                                                    if (!alreadyAdded) {
                                                        stuckJobs.add([
                                                            name: jobName,
                                                            url: jobUrl,
                                                            buildNumber: buildNumberBuild,
                                                            stuckMinutes: stuckMinutes,
                                                            stuckHours: stuckHours,
                                                            buildTimestamp: buildTimestampBuild
                                                        ])
                                                        
                                                        echo "🔴 STUCK JOB FOUND: ${jobName}"
                                                        echo "   Build: #${buildNumberBuild}"
                                                        echo "   Stuck for: ${String.format("%.1f", stuckMinutes as Float)} minutes (${String.format("%.2f", stuckHours as Float)} hours)"
                                                        echo "   URL: ${jenkinsUrl}${jobUrl}/${buildNumberBuild}/"
                                                        echo ""
                                                    }
                                                }
                                            }
                                        } catch (Exception e) {
                                            echo "⚠️  Warning: Error processing build for job '${jobName}': ${e.message}"
                                        }
                                    }
                                }
                            } catch (Exception e) {
                                def errorMsg = e.toString()
                                echo "--- DEBUG: Exception in catch block for job '${jobName}' ---"
                                echo "Exception type: ${e.getClass().getName()}"
                                echo "Exception message: ${errorMsg}"
                                echo "--- END DEBUG ---"
                                // Избегаем вывода LazyMap в сообщениях об ошибках
                                if (errorMsg.contains("LazyMap") || errorMsg.contains("NotSerializableException")) {
                                    echo "⚠️  Warning: Failed to get details for job '${jobName}' (JSON parsing/serialization error)"
                                } else {
                                    echo "⚠️  Warning: Failed to get details for job '${jobName}': ${errorMsg}"
                                }
                            }
                        }
                        
                        // Проверяем очередь
                        echo "--- Checking Build Queue ---"
                        try {
                            def queueInfo = sh(
                                script: """
                                    curl -s --connect-timeout 5 --max-time 10 -u admin:admin123 '${jenkinsUrl}/queue/api/json' 2>&1 || echo ""
                                """,
                                returnStdout: true
                            ).trim()
                            
                            // Отладочный вывод JSON (всегда, даже если пустой)
                            echo "--- DEBUG: Queue JSON ---"
                            echo "Response length: ${queueInfo.length()}"
                            if (queueInfo) {
                                def queueJsonPreview = queueInfo.length() > 1000 ? queueInfo.substring(0, 1000) + "..." : queueInfo
                                echo queueJsonPreview
                            } else {
                                echo "Response is empty!"
                            }
                            echo "--- END DEBUG ---"
                            
                            if (queueInfo && queueInfo.startsWith("{")) {
                                
                                try {
                                    def queue = parseJson(queueInfo)
                                    def items = []
                                    
                                    try {
                                        def itemsValue = queue.items
                                        if (itemsValue != null && itemsValue instanceof List) {
                                            items = itemsValue
                                        }
                                    } catch (MissingPropertyException e) {
                                        // items отсутствует, это нормально (пустая очередь)
                                    } catch (Exception e) {
                                        // Другие ошибки доступа к items
                                        def errorMsg = e.toString()
                                        echo "--- DEBUG: Exception accessing queue.items ---"
                                        echo "Exception type: ${e.getClass().getName()}"
                                        echo "Exception message: ${errorMsg}"
                                        echo "--- END DEBUG ---"
                                        if (!errorMsg.contains("LazyMap") && !errorMsg.contains("MissingPropertyException")) {
                                            // Тихо игнорируем ошибки доступа к items
                                        }
                                    }
                                        
                                        for (item in items) {
                                        def taskName = 'Unknown'
                                        def taskUrl = ''
                                        def why = 'No reason'
                                        def inQueueSince = 0
                                        
                                        try {
                                            // Безопасно извлекаем значения из LazyMap через прямой доступ
                                            try {
                                                def task = item.task
                                                if (task != null) {
                                                    try {
                                                        taskName = task.name ?: 'Unknown'
                                                    } catch (Exception e) {
                                                        taskName = 'Unknown'
                                                    }
                                                    
                                                    try {
                                                        taskUrl = task.url ?: ''
                                                    } catch (Exception e) {
                                                        taskUrl = ''
                                                    }
                                                }
                                            } catch (Exception e) {
                                                // Игнорируем ошибки доступа к task
                                            }
                                            
                                            try {
                                                def whyValue = item.why
                                                if (whyValue != null) {
                                                    why = String.valueOf(whyValue)
                                                }
                                            } catch (Exception e) {
                                                // Игнорируем ошибки доступа к why
                                            }
                                            
                                            try {
                                                def inQueueSinceValue = item.inQueueSince
                                                if (inQueueSinceValue != null) {
                                                    inQueueSince = inQueueSinceValue instanceof Number ? inQueueSinceValue : 0
                                                }
                                            } catch (Exception e) {
                                                // Игнорируем ошибки доступа к inQueueSince
                                            }
                                        } catch (Exception e) {
                                            def errorMsg = e.toString()
                                            if (!errorMsg.contains("LazyMap")) {
                                                echo "⚠️  Warning: Could not parse queue item: ${errorMsg}"
                                            }
                                            continue
                                        }
                                        
                                        if (inQueueSince > 0) {
                                            def queueAge = currentTime - inQueueSince
                                            
                                            if (queueAge > stuckThresholdMs) {
                                                def queueMinutes = queueAge / (60.0 * 1000.0)
                                                def queueHours = queueMinutes / 60.0
                                                
                                                queuedJobs.add([
                                                    name: taskName,
                                                    url: taskUrl,
                                                    queueMinutes: queueMinutes,
                                                    queueHours: queueHours,
                                                    why: why
                                                ])
                                                
                                                echo "🟡 STUCK IN QUEUE: ${taskName}"
                                                echo "   In queue for: ${String.format("%.1f", queueMinutes as Float)} minutes (${String.format("%.2f", queueHours as Float)} hours)"
                                                echo "   Reason: ${why}"
                                                echo "   URL: ${taskUrl}"
                                                echo ""
                                            }
                                        }
                                    }
                                } catch (Exception e) {
                                    echo "⚠️  Warning: Failed to parse queue info: ${e.message}"
                                }
                            }
                        } catch (Exception e) {
                            def errorMsg = e.toString()
                            echo "--- DEBUG: Exception in catch block for queue ---"
                            echo "Exception type: ${e.getClass().getName()}"
                            echo "Exception message: ${errorMsg}"
                            echo "--- END DEBUG ---"
                            // Избегаем вывода LazyMap в сообщениях об ошибках
                            if (errorMsg.contains("LazyMap") || errorMsg.contains("NotSerializableException")) {
                                echo "⚠️  Warning: Failed to get queue info (JSON parsing/serialization error)"
                            } else {
                                echo "⚠️  Warning: Failed to get queue info: ${errorMsg}"
                            }
                        }
                        
                        echo "=========================================="
                        echo "=== Summary ==="
                        echo "=========================================="
                        echo ""
                        try {
                            echo "Total jobs checked: ${jobsList.size()}"
                            echo "Stuck jobs (building > ${stuckThresholdMinutes} min): ${stuckJobs.size()}"
                            echo "Building jobs (normal): ${buildingJobs.size()}"
                            echo "Stuck in queue: ${queuedJobs.size()}"
                            echo ""
                        } catch (Exception e) {
                            echo "⚠️  Warning: Failed to display summary: ${e.message}"
                        }
                        
                        if (stuckJobs.size() > 0) {
                            echo "🔴 STUCK JOBS LIST:"
                            stuckJobs.eachWithIndex { stuck, index ->
                                echo "  ${index + 1}. ${stuck.name} #${stuck.buildNumber}"
                                echo "     Stuck for: ${String.format("%.1f", stuck.stuckMinutes as Float)} minutes"
                                echo "     URL: ${stuck.url}${stuck.buildNumber}/"
                                
                                // Автоматическая отмена, если включена
                                if (params.AUTO_CANCEL) {
                                    try {
                                        def cancelResult = sh(
                                            script: """
                                                curl -s -X POST --connect-timeout 5 --max-time 10 -u admin:admin123 '${jenkinsUrl}${stuck.url}${stuck.buildNumber}/stop' 2>&1 || echo ""
                                            """,
                                            returnStdout: true
                                        ).trim()
                                        
                                        echo "     ✅ Cancelled automatically"
                                    } catch (Exception e) {
                                        echo "     ⚠️  Failed to cancel: ${e.message}"
                                    }
                                }
                                echo ""
                            }
                        }
                        
                        if (queuedJobs.size() > 0) {
                            echo "🟡 STUCK IN QUEUE:"
                            queuedJobs.eachWithIndex { queued, index ->
                                echo "  ${index + 1}. ${queued.name}"
                                echo "     In queue for: ${String.format("%.1f", queued.queueMinutes as Float)} minutes"
                                echo "     Reason: ${queued.why}"
                                echo ""
                            }
                        }
                        
                        if (buildingJobs.size() > 0 && stuckJobs.size() == 0) {
                            echo "✅ All building jobs are within normal time limits"
                        }
                        
                        echo "=========================================="
                        echo "Detection completed"
                        echo "=========================================="
                        
                        // Если найдены зависшие джобы и не включена автоканацеляция - падаем с ошибкой
                        if (stuckJobs.size() > 0 && !params.AUTO_CANCEL) {
                            error("❌ ERROR: Found ${stuckJobs.size()} stuck job(s)!")
                        }
                        
                        // Если найдены зависшие в очереди
                        if (queuedJobs.size() > 0) {
                            echo "⚠️  WARNING: Found ${queuedJobs.size()} job(s) stuck in queue!"
                        }
                }
            }
        }
    }
    
    post {
        always {
            echo "Stuck jobs detection completed"
        }
        success {
            echo "✅ No stuck jobs detected"
        }
        failure {
            echo "❌ Stuck jobs detected or detection failed"
        }
    }
}
