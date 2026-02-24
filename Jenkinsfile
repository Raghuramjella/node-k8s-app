pipeline {
    agent any

    environment {
        IMAGE = "raghuram004/node-k8s-app"
    }

    stages {

        stage('Checkout from GitHub') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/raghuramjella/node-k8s-app.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '''
                docker build -t %IMAGE%:%BUILD_NUMBER% .
                docker tag %IMAGE%:%BUILD_NUMBER% %IMAGE%:latest
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                bat '''
                docker push %IMAGE%:%BUILD_NUMBER%
                docker push %IMAGE%:latest
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                bat '''
                kubectl apply -f k8s\\deployment.yaml
                kubectl apply -f k8s\\service.yaml
                '''
            }
        }
    }
}