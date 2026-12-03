
pipeline {
    agent { label 'ec2-dev' }

    environment {
        DOCKERHUB_CREDENTIALS_ID = 'dockerhub_credentials'
        IMAGE_TAG = "${env.BRANCH_NAME}-${env.BUILD_NUMBER}"
    }

    options {
        skipStagesAfterUnstable()
        timestamps()
    }

    stages {

        stage('Checkout Source') {
            steps {
                checkout scm
            }
        }

        stage('Docker Hub Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKERHUB_CREDENTIALS_ID}",
                    usernameVariable: 'DH_USER',
                    passwordVariable: 'DH_PASS'
                )]) {
                    script {
                        env.DOCKERHUB_USER = env.DH_USER
                    }

                    sh '''
                        set +x
                        echo "$DH_PASS" | docker login \
                            -u "$DH_USER" --password-stdin
                    '''
                }
            }
        }

        stage('Build & Tag Images') {
            steps {
                script {
                    env.BACKEND_TAG_DH =
                        "${env.DOCKERHUB_USER}/three-tier-app-backend:${env.IMAGE_TAG}"

                    env.FRONTEND_TAG_DH =
                        "${env.DOCKERHUB_USER}/three-tier-app-frontend:${env.IMAGE_TAG}"
                }

                sh '''
                    docker build -t "$BACKEND_TAG_DH" ./backend
                    docker build -t "$FRONTEND_TAG_DH" ./frontend
                '''
            }
        }

        stage('Push Images to Docker Hub') {
            steps {
                sh '''
                    docker push "$BACKEND_TAG_DH"
                    docker push "$FRONTEND_TAG_DH"
                '''
            }
        }

        stage('Prepare .env for Compose') {
            steps {
                writeFile file: '.env', text: """BACKEND_IMAGE=${env.BACKEND_TAG_DH}
FRONTEND_IMAGE=${env.FRONTEND_TAG_DH}
"""
                sh 'cat .env'
            }
        }

        stage('Approval (Stg/Prod Only)') {
            when {
                anyOf {
                    branch 'stg'
                    branch 'prod'
                }
            }

            steps {
                input message: "Deploy to ${env.BRANCH_NAME}?",
                      ok: 'Deploy'
            }
        }

        stage('Deploy Environment') {
            steps {
                sh '''
                    docker compose \
                        --env-file .env \
                        -f docker-compose.yml pull

                    docker compose \
                        --env-file .env \
                        -f docker-compose.yml up -d --remove-orphans
                '''
            }
        }

        stage('Cleanup Local Images') {
            steps {
                sh '''
                    docker rmi "$BACKEND_TAG_DH" "$FRONTEND_TAG_DH" || true
                '''
            }
        }
    }

    post {
        success {
            echo "Deployment successful! Environment: ${env.BRANCH_NAME}, Tag: ${env.IMAGE_TAG}"
        }

        failure {
            echo "Deployment failed for ${env.BRANCH_NAME}. Check logs."
        }
    }
}
