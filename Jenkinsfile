pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    environment {
        APP_NAME = 'shopcalc-91'
        APP_PORT = '8091'
        REG_NO   = 'FA23-BSE-091'
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'
                archiveArtifacts artifacts: 'target/shopcalc.jar', fingerprint: true
            }
        }

        stage('Docker Build') {
            steps {
                sh "docker build -t ${APP_NAME}:${BUILD_NUMBER} ."
            }
        }

        stage('Manual Approval') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    input message: "Approve deployment of ${APP_NAME}:${BUILD_NUMBER} to port ${APP_PORT}?", ok: 'Deploy'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh """
                    docker rm -f ${APP_NAME} || true
                    docker run -d --name ${APP_NAME} -p ${APP_PORT}:8080 -e REG_NO=${REG_NO} ${APP_NAME}:${BUILD_NUMBER}
                """
            }
        }

        stage('Smoke Test') {
            steps {
                sh """
                    sleep 3
                    R1=\$(curl -s http://localhost:${APP_PORT}/score?x=5 | tr -d '\\r\\n')
                    R2=\$(curl -s http://localhost:${APP_PORT}/score?x=10 | tr -d '\\r\\n')
                    echo "Smoke Test x=5 -> \${R1} (expected 15)"
                    echo "Smoke Test x=10 -> \${R2} (expected 30)"
                    if [ "\${R1}" != "15" ] || [ "\${R2}" != "30" ]; then
                        echo "SMOKE TEST FAILED!"
                        exit 1
                    fi
                    echo "SMOKE TEST PASSED!"
                """
            }
        }
    }

    post {
        success {
            echo "SUCCESS: ${APP_NAME}:${BUILD_NUMBER} deployed and verified on port ${APP_PORT}."
        }
        failure {
            echo "FAILURE: Pipeline failed for ${APP_NAME} build #${BUILD_NUMBER}."
        }
        always {
            sh 'docker image prune -f'
        }
    }
}