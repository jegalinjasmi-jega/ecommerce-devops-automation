pipeline {
    agent any

    environment {
        IMAGE_NAME = "ecommerce-app"
        IMAGE_TAG = "jenkins-${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/jegalinjasmi-jega/ecommerce-devops-automation.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }

        stage('Import Image to Kubernetes') {
            steps {
                sh '''
                docker save ${IMAGE_NAME}:${IMAGE_TAG} -o /tmp/ecommerce-image.tar
                sudo k3s ctr images import /tmp/ecommerce-image.tar
                sudo rm -f /tmp/ecommerce-image.tar
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                TOKEN=$(cat /var/lib/jenkins/.kube/token)

                KUBECONFIG=/dev/null k3s kubectl \
                --server=https://127.0.0.1:6443 \
                --certificate-authority=/var/lib/jenkins/.kube/server-ca.crt \
                --token="$TOKEN" \
                set image deployment/ecommerce \
                ecommerce-app=${IMAGE_NAME}:${IMAGE_TAG}

                KUBECONFIG=/dev/null k3s kubectl \
                --server=https://127.0.0.1:6443 \
                --certificate-authority=/var/lib/jenkins/.kube/server-ca.crt \
                --token="$TOKEN" \
                rollout status deployment/ecommerce
                '''
            }
        }
    }

    post {
        success {
            echo 'ShopEasy deployed successfully!'
        }
        failure {
            echo 'ShopEasy deployment failed. Check the console output.'
        }
    }
}
