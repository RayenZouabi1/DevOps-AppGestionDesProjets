pipeline {
    agent any

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    environment {
        BACKEND_IMAGE  = 'rayenzouabi1/gestion-projets-backend'
        FRONTEND_IMAGE = 'rayenzouabi1/gestion-projets-frontend'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/RayenZouabi1/DevOps-AppGestionDesProjets.git'
            }
        }
        stage('Compile') {
            steps {
                dir('backend') {
                    sh 'mvn compile'
                }
            }
        }
        stage('Build Docker images') {
            steps {
                sh 'docker compose build'
                sh 'docker tag $BACKEND_IMAGE:latest $BACKEND_IMAGE:$BUILD_NUMBER'
                sh 'docker tag $FRONTEND_IMAGE:latest $FRONTEND_IMAGE:$BUILD_NUMBER'
            }
        }
        stage('Push Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
                    sh 'docker push $BACKEND_IMAGE:latest && docker push $BACKEND_IMAGE:$BUILD_NUMBER'
                    sh 'docker push $FRONTEND_IMAGE:latest && docker push $FRONTEND_IMAGE:$BUILD_NUMBER'
                }
            }
        }
        stage('Deploy (Docker Compose)') {
            steps {
                sh 'docker compose up -d'
                sh 'docker compose ps'
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
