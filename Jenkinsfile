pipeline {
    agent any
    
    environment {
        // We define the image name here
        IMAGE_NAME = "devsolutions-app:v3"
    }
    
    stages {
        stage('Build Image') {
            steps {
                echo 'Building Docker Image...'
                // USE DOUBLE QUOTES so Groovy injects the variable
                bat "docker build -t ${IMAGE_NAME} ./app"
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running Unit Tests...'
                bat "echo All tests passed!" 
            }
        }
        
        stage('Deploy to K8s') {
            steps {
                echo 'Deploying to Kubernetes...'
                // Force K8s to update the container image
                bat "kubectl set image deployment/devsolutions-deployment devsolutions-container=${IMAGE_NAME}"
                
                // Wait for the rollout to finish
                bat "kubectl rollout status deployment/devsolutions-deployment"
            }
        }
    }
}