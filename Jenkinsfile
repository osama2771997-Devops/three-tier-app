
@Library('sharedLib') _

pipeline {
    agent any

    environment {
         BRANCH = env.BRANCH_NAME ?: 'main'
         IMAGE_TAG = "${env.BRANCH_NAME ?: 'main'}-${env.BUILD_NUMBER}"
         COMPOSE_FILE = "docker-compose.yml"
    }

    stages {
        stage('Checkout') {
            steps {
                checkoutSource()
            }
        }

        stage('Docker Login') {
            steps {
                dockerLogin('dockerhub-credentials')
            }
        }

        stage('Build Images') {
            steps {
                buildImages('./backend', './frontend', IMAGE_TAG)
            }
        }

        stage('Push Images') {
            steps {
                pushImages()
            }
        }

        stage('Prepare .env') {
            steps {
                prepareEnvFile()
            }
        }

        stage('Deploy') {
            steps {
                script {
                    deployApp(COMPOSE_FILE, env.BRANCH_NAME)
                }
            }
        }

        stage('Cleanup') {
            steps {
                cleanupImages()
            }
        }
    }

   post {
    success {
        echo "Deployment successful for ${env.BRANCH_NAME ?: env.GIT_BRANCH ?: 'unknown'}"
    }

    failure {
        echo "Deployment failed for ${env.BRANCH_NAME ?: env.GIT_BRANCH ?: 'unknown'}"
    }
}
    }
