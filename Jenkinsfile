pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "aayanc/flask-app"
        DOCKER_TAG   = "${BUILD_NUMBER}"
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Code checked out from Git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} ."
                sh "docker tag ${DOCKER_IMAGE}:${DOCKER_TAG} ${DOCKER_IMAGE}:latest"
                echo 'Docker image built successfully'
            }
        }

        stage('Push to DockerHub') {
            steps {
                sh "echo ${DOCKERHUB_CREDENTIALS_PSW} | docker login -u ${DOCKERHUB_CREDENTIALS_USR} --password-stdin"
                sh "docker push ${DOCKER_IMAGE}:${DOCKER_TAG}"
                sh "docker push ${DOCKER_IMAGE}:latest"
                echo 'Image pushed to DockerHub'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh "sed -i 's|aayanc/flask-app:latest|${DOCKER_IMAGE}:${DOCKER_TAG}|g' deployment.yaml"
                sh "kubectl apply -f deployment.yaml"
                sh "kubectl apply -f service.yaml"
                sh "kubectl rollout status deployment/flask-app"
                echo 'Deployed to Kubernetes successfully'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh "kubectl get pods -l app=flask-app"
                sh "kubectl get svc flask-app-service"
            }
        }
    }

    post {
        success { echo 'VLE 7 Pipeline SUCCESS' }
        failure { echo 'VLE 7 Pipeline FAILED' }
    }
}
