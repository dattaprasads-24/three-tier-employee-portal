pipeline {
    agent any

    environment {
        REGISTRY = "dattaprasads-24" // Your Docker Hub username
        BACKEND_IMAGE = "employee-backend"
        FRONTEND_IMAGE = "employee-frontend"
        
        // AWS Infrastructure Details (Replace with your actual AWS Instance IDs)
        BACKEND_INSTANCE_ID = "i-06d5f5dc8853e2704" 
        FRONTEND_INSTANCE_ID = "i-089955e1bd04bc38c" 
        DB_PRIVATE_IP = "10.0.3.245" // Private IP of your Database/Backend server
    }

    stages {
        stage('Clone Source Code') {
            steps {
                // Pulling the latest code from GitHub repository
                checkout scm
            }
        }

        stage('Build & Push Backend') {
            steps {
                dir('backend') {
                    // Building the backend Docker image locally on Jenkins
                    sh "docker build -t ${REGISTRY}/${BACKEND_IMAGE}:latest ."
                    // Note: 'docker login' credentials will be integrated here later for repository push
                }
            }
        }

        stage('Build & Push Frontend') {
            steps {
                dir('frontend') {
                    // Building the frontend Docker image locally on Jenkins
                    sh "docker build -t ${REGISTRY}/${FRONTEND_IMAGE}:latest ."
                }
            }
        }

        stage('Deploy via AWS SSM') {
            steps {
                script {
                    echo "Deploying applications to target servers using AWS Systems Manager..."
                    
                    // 1. Deploying Backend Application via AWS SSM
                    sh """
                    aws ssm send-command \
                        --instance-ids "${BACKEND_INSTANCE_ID}" \
                        --document-name "AWS-RunShellScript" \
                        --parameters 'commands=["sudo docker rm -f employee-backend-container || true", "sudo docker run -d --name employee-backend-container -p 5000:5000 -e DB_HOST=${DB_PRIVATE_IP} --restart always ${REGISTRY}/${BACKEND_IMAGE}:latest"]' \
                        --region ap-south-1
                    """

                    // 2. Deploying Frontend Application via AWS SSM
                    sh """
                    aws ssm send-command \
                        --instance-ids "${FRONTEND_INSTANCE_ID}" \
                        --document-name "AWS-RunShellScript" \
                        --parameters 'commands=["sudo docker rm -f nginx-frontend-container || true", "sudo docker run -d --name nginx-frontend-container -p 80:80 --restart always ${REGISTRY}/${FRONTEND_IMAGE}:latest"]' \
                        --region ap-south-1
                    """
                }
            }
        }
    }
}
