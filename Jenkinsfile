
pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'osamasdevopslearning'

        BACKEND_IMAGE = 'osamasdevopslearning/three-tier-backend'
        FRONTEND_IMAGE = 'osamasdevopslearning/three-tier-frontend'

        IMAGE_TAG = "${BUILD_NUMBER}"

        COMPOSE_FILE = 'docker-compose.yml'
    }

    stages {

        stage('Checkout Source') {
            steps {
                checkout scm
            }
        }

        stage('Docker Hub Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'DockerHubCred',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKERHUB_PASS" | docker login \
                        -u "$DOCKERHUB_USER" --password-stdin
                    '''
                }
            }
        }

        stage('Build & Tag Images') {
            steps {
                script {
                    sh '''
                        docker build \
                        -t ${BACKEND_IMAGE}:${IMAGE_TAG} \
                        -t ${BACKEND_IMAGE}:latest \
                        ./backend

                        docker build \
                        -t ${FRONTEND_IMAGE}:${IMAGE_TAG} \
                        -t ${FRONTEND_IMAGE}:latest \
                        ./frontend
                    '''
                }
            }
        }

        stage('Push Images to Docker Hub') {
            steps {
                sh '''
                    docker push ${BACKEND_IMAGE}:${IMAGE_TAG}
                    docker push ${BACKEND_IMAGE}:latest

                    docker push ${FRONTEND_IMAGE}:${IMAGE_TAG}
                    docker push ${FRONTEND_IMAGE}:latest
                '''
            }
        }

        stage('Prepare .env for Compose') {
            steps {
                sh '''
                    cat > .env <<EOF
BACKEND_IMAGE=${BACKEND_IMAGE}
FRONTEND_IMAGE=${FRONTEND_IMAGE}
IMAGE_TAG=${IMAGE_TAG}
EOF
                '''
            }
        }

        stage('Approval for Staging / Prod Deploy') {
            steps {
                script {
                    input message: 'Approve deployment?',
                          ok: 'Deploy'
                }
            }
        }

        stage('Deploy Environment') {
            steps {
                sh '''
                    docker compose \
                    -f ${COMPOSE_FILE} \
                    --env-file .env \
                    up -d --remove-orphans
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    docker compose ps
                '''
            }
        }

        stage('Cleanup Local Images') {
            steps {
                sh '''
                    docker image prune -f
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment completed successfully!'
        }

        failure {
            echo 'Deployment failed. Please check the Jenkins console output.'
        }

        always {
            sh 'docker logout || true'
        }
    }
}
