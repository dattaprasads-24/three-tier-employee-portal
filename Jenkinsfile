pipeline {
    agent any

    environment {
        REGISTRY = "dattaprasads-24" // Your Docker Hub username
        BACKEND_IMAGE = "employee-backend"
        FRONTEND_IMAGE = "employee-frontend"
        
        // AWS Infrastructure Details (Ensure these are your active instance IDs)
        BACKEND_INSTANCE_ID = "i-06d5f5dc8853e2704" 
        FRONTEND_INSTANCE_ID = "i-061dd7dc8997676df" 
        DB_PRIVATE_IP = "10.0.3.245" // Your Database Private IP
    }

    stages {
        stage('Clone Source Code') {
            steps {
                checkout scm
            }
        }

        stage('Build & Push Backend') {
            steps {
                dir('backend') {
                    sh "docker build -t ${REGISTRY}/${BACKEND_IMAGE}:latest ."
                    
                    // Securely logging into Docker Hub and pushing the backend image
                    withCredentials([usernamePassword(credentialsId: 'docker-hub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                        sh "echo \$DOCKER_PASS | docker login -u \$DOCKER_USER --password-stdin"
                        sh "docker push ${REGISTRY}/${BACKEND_IMAGE}:latest"
                    }
                }
            }
        }

        stage('Build & Push Frontend') {
            steps {
                dir('frontend') {
                    sh "docker build -t ${REGISTRY}/${FRONTEND_IMAGE}:latest ."
                    
                    // Pushing the frontend image to Docker Hub
                    withCredentials([usernamePassword(credentialsId: 'docker-hub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                        sh "echo \$DOCKER_PASS | docker login -u \$DOCKER_USER --password-stdin"
                        sh "docker push ${REGISTRY}/${FRONTEND_IMAGE}:latest"
                    }
                }
            }
        }

        stage('Deploy via AWS SSM') {
            steps {
                script {
                    echo "Deploying latest images from Docker Hub to target servers..."
                    
                    // 1. Deploy Backend (Pulls latest from Docker Hub on the target server)
                    sh """
                    aws ssm send-command \
                        --instance-ids "${BACKEND_INSTANCE_ID}" \
                        --document-name "AWS-RunShellScript" \
                        --parameters 'commands=["sudo docker rm -f employee-backend-container || true", "sudo docker pull ${REGISTRY}/${BACKEND_IMAGE}:latest", "sudo docker run -d --name employee-backend-container -p 5000:5000 -e DB_HOST=${DB_PRIVATE_IP} --restart always ${REGISTRY}/${BACKEND_IMAGE}:latest"]' \
                        --region ap-south-1
                    """

                    // 2. Deploy Frontend (Pulls latest from Docker Hub on the target server)
                    sh """
                    aws ssm send-command \
                        --instance-ids "${FRONTEND_INSTANCE_ID}" \
                        --document-name "AWS-RunShellScript" \
                        --parameters 'commands=["sudo docker rm -f nginx-frontend-container || true", "sudo docker pull ${REGISTRY}/${FRONTEND_IMAGE}:latest", "sudo docker run -d --name nginx-frontend-container -p 80:80 --restart always ${REGISTRY}/${FRONTEND_IMAGE}:latest"]' \
                        --region ap-south-1
                    """
                }
            }
        }
    }
}
