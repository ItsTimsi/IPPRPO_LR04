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
    agent {
        label 'windows-java21-agent'
    }

    tools {
        maven 'maven3'
        jdk 'jdk21'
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
                def completed = stageTimings.findAll { _, timing -> timing.duration != null }

                def textLines = completed
                        .collect { name, timing -> "${name}: ${timing.duration} ms" }
                        .join('\n')
                echo "=== Stage timing summary ===\n${textLines}"

                writeFile file: 'stage-timings.txt',
                          text: "Stage timing summary\n${textLines}\n"

                def csvLines = ['stage,duration_ms']
                completed.each { name, timing ->
                    csvLines << "${name},${timing.duration}"
                }
                writeFile file: 'stage-timings.csv',
                          text: csvLines.join('\n') + '\n'
            }

            // Публикация результатов модульных и интеграционных тестов
            junit allowEmptyResults: true,
                  testResults: 'target/surefire-reports/TEST-*.xml,target/failsafe-reports/TEST-*.xml'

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
