pipeline {
    agent any

    environment {
        GIT_REPO = 'https://github.com/sreekantht62/Java-project.git'
        AWS_REGION = 'us-east-1'
        AWS_ACCOUNT_ID = '541819790540'
        ECR_REPO_NAME = 'test-project1'
        ECR_REPO_URI = '541819790540.dkr.ecr.us-east-1.amazonaws.com/test-project1'
        IMAGE_TAG = "${BUILD_NUMBER}"
        IMAGE_URI = "${ECR_REPO_URI}:${IMAGE_TAG}"
        MAVEN_OPTS = '-Xmx384m -Xms128m'
    }

    stages {

        stage('1. Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
                git branch: 'main', url: "${GIT_REPO}"
            }
        }

        stage('2. Build') {
            steps {
                echo 'Building with Maven...'
                sh 'mvn clean package -DskipTests -o'
                sh 'ls -lh target/*.war'
            }
        }

                       stage('3. Check AWS CLI') {
            steps {
                sh '''
                    if ! command -v aws &> /dev/null; then
                        echo "Installing AWS CLI..."
                        sudo apt update
                        sudo apt install -y unzip curl
                        curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
                        unzip -q awscliv2.zip
                        sudo ./aws/install --update
                    fi
                    aws --version
                '''
            }
        }

        stage('4. Login to AWS ECR') {
            steps {
                // Jenkins lo AWS Credentials add chesi, Credentials ID ivvu
                // Leda EC2 ki IAM Role attach chesi unte idi direct work avuthundi
                sh '''
                    aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
                '''
            }
        }

        stage('5. Build Docker Image') {
            steps {
                echo 'Building Docker Image...'
                sh "docker build -t ${IMAGE_URI} ."
                sh "docker tag ${IMAGE_URI} ${ECR_REPO_URI}:latest"
                sh 'docker images'
            }
        }

        stage('6. Push to ECR') {
            steps {
                echo 'Pushing to ECR...'
                sh "docker push ${IMAGE_URI}"
                sh "docker push ${ECR_REPO_URI}:latest"
            }
        }
    }

    post {
        success {
            echo "SUCCESS! Image pushed to ECR: ${IMAGE_URI}"
        }
        failure {
            echo 'Pipeline FAILED - Check logs'
        }
    }
}
