pipeline {
    agent any
    environment {
        IMAGE_NAME = "docker-jenkins"
    }
    stages {
        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${IMAGE_NAME}:latest")
                }
            }
        }
        stage('Run Container') {
            steps {
                script {
                    sh "docker run -d -p 3000:3000 ${IMAGE_NAME}:latest"
                }
            }
        }
    }
}
