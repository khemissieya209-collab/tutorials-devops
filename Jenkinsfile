pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Maven') {
            steps {
                sh 'docker run --rm --volumes-from jenkins -v maven_repo:/root/.m2 -w "$WORKSPACE/spring-boot-server" maven:3.9-eclipse-temurin-8 mvn -B clean package -DskipTests'
            }
        }

        stage('Build Images') {
            steps {
                sh 'docker build -t eyakhhh/springboot-angular-app:1.0 spring-boot-server'
                sh 'docker build -t eyakhhh/angular-frontend:1.0 angular-15-client'
            }
        }

        stage('Push Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_TOKEN')]) {
                    sh 'echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh 'docker push eyakhhh/springboot-angular-app:1.0'
                    sh 'docker push eyakhhh/angular-frontend:1.0'
                }
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([string(credentialsId: 'mysql-password', variable: 'MYSQL_ROOT_PASSWORD')]) {
                    sh 'docker compose -p spring-boot-angular-15-mysql-example up -d --wait'
                    sh 'docker compose -p spring-boot-angular-15-mysql-example ps'
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout'
        }
    }
}
