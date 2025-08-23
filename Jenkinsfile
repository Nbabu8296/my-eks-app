pipeline {
    agent any
    environment {
        AWS_REGION = 'ap-south-1'
        ECR_REPO = '153718961602.dkr.ecr.ap-south-1.amazonaws.com/my-app-repo'
        IMAGE_TAG = "${BUILD_NUMBER}"
        SONAR_TOKEN = credentials('sonar-token')
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Test') {
            steps { sh 'npm install && npm test' }
        }
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'sonar-scanner -Dsonar.projectKey=my-app -Dsonar.sources=. -Dsonar.host.url=http://localhost:9000 -Dsonar.login=${SONAR_TOKEN}'
                }
            }
        }
        stage('Build Docker Image') {
            steps { sh "docker build -t ${ECR_REPO}:${IMAGE_TAG} ." }
        }
        stage('Push to ECR') {
            steps {
                withAWS(region: AWS_REGION, credentials: 'aws-creds') {
                    sh "aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REPO}"
                    sh "docker push ${ECR_REPO}:${IMAGE_TAG}"
                }
            }
        }
        stage('Deploy to EKS') {
            steps {
                withAWS(region: AWS_REGION, credentials: 'aws-creds') {
                    sh "sed -i 's|IMAGE_TAG|${IMAGE_TAG}|' deployment.yaml"
                    sh "kubectl apply -f deployment.yaml"
                }
            }
        }
    }
}
