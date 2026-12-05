/*
 * Jenkins Declarative Pipeline для проекта task-manager-cicd.
 *
 * Индивидуальное задание № 14 (часть 1):
 * фиксация и анализ времени выполнения основных этапов Pipeline.
 *
 * Дополнительно добавлен этап Quality Gate (JaCoCo), чтобы отладить
 * локально задание № 14 (часть 2) — автоматический контроль качества
 * при создании Pull Request. Затем та же проверка переносится в
 * GitHub Actions Workflow.
 */

def stageTimings = [:]

pipeline {
    /*
     * Для строгого соответствия методичке используется Windows Agent
     * с меткой windows-java21-agent. Если агент ещё не настроен,
     * замените блок на: agent any
     */
    agent any

    tools {
        maven 'maven3'
        jdk 'jdk25'
    }

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '20'))
        disableConcurrentBuilds()
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    stageTimings['Checkout'] = [start: System.currentTimeMillis()]
                }
                echo 'Получение исходного кода из Git'
                checkout scm
            }
            post {
                always {
                    script {
                        def timing = stageTimings['Checkout']
                        if (timing?.start != null) {
                            timing.duration = System.currentTimeMillis() - timing.start
                        }
                    }
                }
            }
        }

        stage('Toolchain') {
            steps {
                script {
                    stageTimings['Toolchain'] = [start: System.currentTimeMillis()]
                }
                echo 'Проверка Java'
                bat 'java -version'
                echo 'Проверка Maven'
                bat 'mvn -version'
                echo 'Проверка Git'
                bat 'git --version'
            }
            post {
                always {
                    script {
                        def timing = stageTimings['Toolchain']
                        if (timing?.start != null) {
                            timing.duration = System.currentTimeMillis() - timing.start
                        }
                    }
                }
            }
        }

        stage('Build and Verify') {
            steps {
                script {
                    stageTimings['Build and Verify'] = [start: System.currentTimeMillis()]
                }
                echo 'Запуск полной проверки проекта: компиляция, модульные и интеграционные тесты'
                bat 'mvn -B -ntp clean verify'
            }
            post {
                always {
                    script {
                        def timing = stageTimings['Build and Verify']
                        if (timing?.start != null) {
                            timing.duration = System.currentTimeMillis() - timing.start
                        }
                    }
                }
            }
        }

        stage('Quality Gate (JaCoCo)') {
            steps {
                script {
                    stageTimings['Quality Gate (JaCoCo)'] = [start: System.currentTimeMillis()]
                }
                echo 'Проверка минимального покрытия кода (порог 60% строк)'
                bat 'mvn -B -ntp jacoco:check'
            }
            post {
                always {
                    script {
                        def timing = stageTimings['Quality Gate (JaCoCo)']
                        if (timing?.start != null) {
                            timing.duration = System.currentTimeMillis() - timing.start
                        }
                    }
                }
            }
        }

        stage('Generate Reports') {
            steps {
                script {
                    stageTimings['Generate Reports'] = [start: System.currentTimeMillis()]
                }
                echo 'Формирование HTML-отчёта Surefire'
                bat 'mvn -B -ntp surefire-report:report-only'
                echo 'Формирование HTML-отчёта JaCoCo'
                bat 'mvn -B -ntp jacoco:report'
            }
            post {
                always {
                    script {
                        def timing = stageTimings['Generate Reports']
                        if (timing?.start != null) {
                            timing.duration = System.currentTimeMillis() - timing.start
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            script {
                try {
                    // Учитываем только этапы, которые действительно выполнялись.
                    // При падении сборки часть stage пропускается — это нормально.
                    def completed = stageTimings.findAll { _, timing -> timing.duration != null }

                    long totalDuration = 0L
                    completed.each { _, timing -> totalDuration += timing.duration }

                    // Поиск самого длительного этапа для вывода в сводку.
                    String slowestName = null
                    long slowestDuration = -1L
                    completed.each { name, timing ->
                        if (timing.duration > slowestDuration) {
                            slowestDuration = timing.duration
                            slowestName = name
                        }
                    }

                    def percentOf = { duration ->
                        if (totalDuration <= 0L) {
                            return 0.0d
                        }
                        // Десятые доли процента считаем в целых числах:
                        // Math.round(BigDecimal) запрещён sandbox-политикой Jenkins.
                        long tenths = (duration * 1000L + totalDuration / 2) / totalDuration
                        return tenths / 10.0d
                    }

                    def textLines = completed
                            .collect { name, timing ->
                                "${name}: ${timing.duration} ms (${percentOf(timing.duration)}%)"
                            }
                            .join('\n')

                    def slowestLine = slowestName != null
                            ? "Slowest stage: ${slowestName} (${slowestDuration} ms, ${percentOf(slowestDuration)}%)"
                            : 'Slowest stage: n/a'

                    def summary = "Stage timing summary\nTotal: ${totalDuration} ms\n${slowestLine}\n${textLines}"
                    echo "=== Stage timing summary ===\n${summary}"

                    writeFile file: 'stage-timings.txt', text: summary + '\n'

                    def csvLines = ['stage,duration_ms,percent']
                    completed.each { name, timing ->
                        csvLines << "${name},${timing.duration},${percentOf(timing.duration)}"
                    }
                    writeFile file: 'stage-timings.csv',
                              text: csvLines.join('\n') + '\n'
                } catch (InterruptedException e) {
                    // Прерывание сборки (Abort) нельзя проглатывать.
                    throw e
                } catch (Exception e) {
                    // Ошибка аналитики не должна блокировать публикацию отчётов.
                    echo "Stage timing analysis failed: ${e.message}"
                }
            }

            // Публикация результатов модульных и интеграционных тестов
            junit allowEmptyResults: true,
                  testResults: 'target/surefire-reports/TEST-*.xml,target/failsafe-reports/TEST-*.xml'

            // Ссылки на HTML-отчёты в боковой панели сборки.
            // Требуется плагин HTML Publisher; если его нет — сборка не падает.
            script {
                try {
                    publishHTML(target: [
                            allowMissing         : true,
                            alwaysLinkToLastBuild: true,
                            keepAll              : true,
                            reportDir            : 'target/site',
                            reportFiles          : 'surefire-report.html',
                            reportName           : 'Surefire Report'
                    ])
                    publishHTML(target: [
                            allowMissing         : true,
                            alwaysLinkToLastBuild: true,
                            keepAll              : true,
                            reportDir            : 'target/site/jacoco',
                            reportFiles          : 'index.html',
                            reportName           : 'JaCoCo Coverage Report'
                    ])
                } catch (InterruptedException e) {
                    throw e
                } catch (Exception e) {
                    echo "HTML Publisher недоступен или отчёт не найден: ${e.message}"
                }
            }

            // Покрытие и тренд в интерфейсе Jenkins.
            // Требуется плагин JaCoCo; при его отсутствии сборка продолжается.
            script {
                try {
                    jacoco execPattern   : 'target/jacoco.exec',
                           classPattern  : 'target/classes',
                           sourcePattern : 'src/main/java'
                } catch (InterruptedException e) {
                    throw e
                } catch (Exception e) {
                    echo "Плагин JaCoCo недоступен или данные покрытия не найдены: ${e.message}"
                }
            }

            // Отчёты и зафиксированное время этапов сохраняются даже при ошибке
            archiveArtifacts artifacts: 'target/surefire-reports/**,target/failsafe-reports/**,target/site/**,stage-timings.txt,stage-timings.csv',
                             allowEmptyArchive: true
        }
        success {
            // Исполняемый JAR архивируется только при успешной сборке
            archiveArtifacts artifacts: 'target/task-manager-cicd-1.0.0.jar',
                             fingerprint: true
        }
        failure {
            echo 'Pipeline завершился с ошибкой.'
            echo 'Необходимо изучить Console Output и отчёты.'
        }
        unstable {
            echo 'Pipeline имеет статус UNSTABLE.'
            echo 'Необходимо проверить результаты тестирования.'
        }
    }
}
