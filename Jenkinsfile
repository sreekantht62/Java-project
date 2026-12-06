pipeline {
    agent any
    environment {
        GIT_REPO = 'https://github.com/sreekantht62/Java-project.git'
        AWS_REGION = 'us-east-1'
        AWS_ACCOUNT_ID = '541819790540'
        ECR_REPO_URI = '541819790540.dkr.ecr.us-east-1.amazonaws.com/test-project1'
        IMAGE_TAG = "${BUILD_NUMBER}"
        IMAGE_URI = "${ECR_REPO_URI}:${IMAGE_TAG}"
        MAVEN_OPTS = '-Xmx384m -Xms128m'
        SONAR_PROJECT_KEY = 'java-project'
    }
    stages {
        stage('1. Checkout') {
            steps {
                git branch: 'main', url: "${GIT_REPO}"
            }
        }
        stage('2. Build') {
            steps {
                sh 'mvn clean package -DskipTests -o'
                sh 'ls -lh target/*.war'
            }
        }
        stage('3. SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:4.0.0.4121:sonar -Dsonar.projectKey=$SONAR_PROJECT_KEY'
                }
            }
        }
        stage('4. Security Scan - Trivy') {
            steps {
                sh '''
                    if ! command -v trivy &> /dev/null; then
                        sudo apt-get install -y wget apt-transport-https gnupg lsb-release
                        wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo gpg --dearmor -o /usr/share/keyrings/trivy.gpg
                        echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/trivy.list
                        sudo apt-get update
                        sudo apt-get install -y trivy
                    fi
                    trivy fs --severity HIGH,CRITICAL .
                '''
            }
        }
        stage('5. Docker Build') {
            steps {
                sh "docker build -t ${IMAGE_URI} ."
                sh "docker tag ${IMAGE_URI} ${ECR_REPO_URI}:latest"
            }
        }
        stage('6. Push to ECR') {
            steps {
                sh '''
                    aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
                    docker push ${IMAGE_URI}
                    docker push ${ECR_REPO_URI}:latest
                '''
            }
        }
    }
}
