
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'risk-aware-dashboard'
        CONTAINER_NAME = 'risk-aware-app'
        APP_PORT = '3000'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out application source code...'
                checkout scm
            }
        }

        stage('Read Risk Level') {
            steps {
                script {
                    def config = readFile('backend/health_config.txt').trim()

                    def matcher = config =~ /RISK_TRIGGER=(LOW|HIGH)/

                    if (!matcher.find()) {
                        error "Invalid or missing RISK_TRIGGER configuration!"
                    }

                    env.RISK_LEVEL = matcher.group(1)

                    echo "Current Risk Level: ${env.RISK_LEVEL}"
                }
            }
        }

        stage('Risk Gatekeeper') {
            steps {
                script {
                    if (env.RISK_LEVEL == 'HIGH') {
                        error 'HIGH RISK DETECTED! Pipeline rejected. Docker build is blocked.'
                    }

                    echo 'LOW RISK DETECTED! Pipeline approved.'
                }
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'

                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                    docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Trivy Vulnerability Scan') {
            steps {
                echo 'Scanning Docker image using Trivy...'

                sh '''
                    trivy image \
                    --scanners vuln \
                    --severity HIGH,CRITICAL \
                    --format table \
                    ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Docker Deploy') {
            steps {
                echo 'Deploying application container...'

                sh '''
                    docker rm -f ${CONTAINER_NAME} || true

                    docker run -d \
                    --name ${CONTAINER_NAME} \
                    --restart unless-stopped \
                    -p ${APP_PORT}:3000 \
                    ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }
    }

    post {
        success {
            echo 'PIPELINE SUCCESSFUL!'
            echo 'Application built, scanned and deployed.'
        }

        failure {
            echo 'PIPELINE FAILED!'
            echo 'Check the failed stage for details.'
        }

        always {
            echo 'Risk-Aware DevOps Pipeline execution completed.'
        }
    }
}
