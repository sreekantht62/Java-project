pipeline {
    agent any

    tools {
        jdk 'jdk17'
        maven 'maven3'
    }

    environment {
        IMAGE_NAME = 'my-app'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('1. Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
                git branch: 'main',
                    url: 'https://github.com/sreekantht62/Java-project.git'
            }
        }

        stage('2. Build') {
            steps {
                echo 'Building with Maven...'
                sh 'mvn clean package -DskipTests'
                sh 'ls -lh target/*.jar'
            }
        }

        stage('3. Docker Build') {
            steps {
                echo 'Building Docker Image...'
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                sh "docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:latest"
                sh 'docker images'
            }
        }
    }

    post {
        success {
            echo 'Stages 1-3 SUCCESS!'
        }
        failure {
            echo 'Pipeline FAILED - Check logs'
        }
    }
}
