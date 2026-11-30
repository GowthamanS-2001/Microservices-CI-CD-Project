pipeline {
    agent any
    environment {
        AWS_REGION            = 'eu-north-1'
        ECR_REGISTRY          = '278758725796.dkr.ecr.eu-north-1.amazonaws.com'
        IMAGE_TAG             = "${env.GIT_COMMIT}"
        SERVICES              = 'user-service order-service payment-service notification-service'
        AWS_ACCESS_KEY_ID     = credentials('aws-access-key-id')
        AWS_SECRET_ACCESS_KEY = credentials('aws-secret-access-key')
    }
    stages {
        stage('Code Checkout') {
            steps { checkout scm }
        }
        stage('Build and Unit Test') {
            steps {
                sh '''
                    for s in $SERVICES; do
                      echo "== testing $s"
                      (cd $s && python3 -m venv .venv && . .venv/bin/activate \
                        && pip install -q -r requirements.txt && pytest -q)
                    done
                '''
            }
        }
        stage('Docker Build') {
            steps {
                sh '''
                    for s in $SERVICES; do
                      docker build --platform linux/amd64 -t $ECR_REGISTRY/$s:$IMAGE_TAG -t $ECR_REGISTRY/$s:latest ./$s
                    done
                '''
            }
        }
        stage('Security Scan') {
            steps {
                sh '''
                    for s in $SERVICES; do
                      docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
                        aquasec/trivy:latest image --exit-code 1 --severity CRITICAL \
                        $ECR_REGISTRY/$s:$IMAGE_TAG
                    done
                '''
            }
        }
        stage('Push Image') {
            steps {
                sh '''
                    aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY
                    for s in $SERVICES; do
                      docker push $ECR_REGISTRY/$s:$IMAGE_TAG
                      docker push $ECR_REGISTRY/$s:latest
                    done
                '''
            }
        }
    }
    post {
        success { echo "Build ${env.BUILD_NUMBER} succeeded." }
        failure { echo "Build ${env.BUILD_NUMBER} failed. See the console output." }
    }
}
