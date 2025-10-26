pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds')
        GITHUB_CREDENTIALS = credentials('github-creds')
        APP_NAME = "myapp"
        DOCKER_REPO = "myrepo"
        GIT_REPO = "https://github.com/kasimDevOps/canary-deployment.git"
        BRANCH = "main"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: "${BRANCH}", credentialsId: 'github-creds', url: "${GIT_REPO}"
            }
        }

        stage('Build Docker Images') {
            steps {
                sh """
                    docker build -t ${DOCKER_REPO}/frontend:latest ./frontend
                    docker build -t ${DOCKER_REPO}/backend:latest ./backend
                    docker build -t ${DOCKER_REPO}/frontend:canary ./frontend
                    docker build -t ${DOCKER_REPO}/backend:canary ./backend
                """
            }
        }

        stage('Push Docker Images') {
            steps {
                sh """
                    echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin
                    docker push ${DOCKER_REPO}/frontend:latest
                    docker push ${DOCKER_REPO}/backend:latest
                    docker push ${DOCKER_REPO}/frontend:canary
                    docker push ${DOCKER_REPO}/backend:canary
                """
            }
        }

        stage('Deploy Stable') {
            steps {
                sh """
                    kubectl apply -f k8s/deployment-base.yaml
                    kubectl apply -f k8s/service.yaml
                """
            }
        }

        stage('Deploy Canary') {
            steps {
                sh """
                    kubectl apply -f k8s/deployment-canary.yaml
                """
            }
        }

        stage('Test Canary') {
            steps {
                sh 'curl -f http://<your-loadbalancer-dns>/ || exit 1'
            }
        }

        stage('Promote Canary') {
            steps {
                input message: "Promote Canary to Stable?"
                sh """
                    kubectl set image deployment/myapp frontend=${DOCKER_REPO}/frontend:canary backend=${DOCKER_REPO}/backend:canary
                    kubectl delete deployment myapp-canary
                """
            }
        }
    }

    post {
        failure {
            echo "Deployment failed! Rollback required."
        }
    }
}
