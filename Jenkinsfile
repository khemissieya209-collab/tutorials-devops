pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    environment {
        BACKEND_IMAGE = 'eyakhhh/springboot-angular-app:1.0'
        FRONTEND_IMAGE = 'eyakhhh/angular-frontend:1.0'
    }

    stages {
        stage('Checkout SCM') {
            steps {
                checkout scm
            }
        }

        stage('Build Images') {
            steps {
                sh "docker build -t ${BACKEND_IMAGE} spring-boot-server"
                sh "docker build -t ${FRONTEND_IMAGE} angular-15-client"
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_TOKEN')]) {
                    sh 'echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh "docker push ${BACKEND_IMAGE}"
                    sh "docker push ${FRONTEND_IMAGE}"
                }
            }
        }

        stage('Docker Compose Up') {
            steps {
                withCredentials([string(credentialsId: 'mysql-password', variable: 'MYSQL_ROOT_PASSWORD')]) {
                    sh 'MYSQL_ROOT_PASSWORD="${MYSQL_ROOT_PASSWORD}" docker compose -p spring-boot-angular-15-mysql-example up -d --wait'
                    sh 'docker compose -p spring-boot-angular-15-mysql-example ps'
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
