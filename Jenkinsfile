pipeline {

    agent any

    environment {
        IMAGE_NAME = "bhatuse2/devops-demo"
        IMAGE_TAG = "${BUILD_NUMBER}"
        CONTAINER_NAME = "devops-container"
        PORT = "8081"
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                echo 'Fetching latest source code from GitHub...'

                git branch: 'main',
                url: 'https://github.com/Bhatuse/jenkins-demo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'

                sh '''
                docker build -t $IMAGE_NAME:$IMAGE_TAG .
                '''
            }
        }

        stage('Login To DockerHub') {
            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {

                    sh '''
                    echo $DOCKER_PASS | docker login \
                    -u $DOCKER_USER --password-stdin
                    '''
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                echo 'Pushing image to DockerHub...'

                sh '''
                docker push $IMAGE_NAME:$IMAGE_TAG
                docker push $IMAGE_NAME:latest
                '''
            }
        }

        stage('Stop Existing Container') {
            steps {
                echo 'Stopping old container if running...'

                sh '''
                docker stop $CONTAINER_NAME || true
                docker rm $CONTAINER_NAME || true
                '''
            }
        }

        stage('Deploy New Container') {
            steps {
                echo 'Deploying latest container...'

                sh '''
                docker run -d \
                --name $CONTAINER_NAME \
                -p $PORT:80 \
                $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Verifying deployment...'

                sh '''
                docker ps
                '''
            }
        }
    }

    post {

        success {
            echo 'Pipeline executed successfully 🚀'
        }

        failure {
            echo 'Pipeline failed ❌'
        }

        always {
            echo 'Cleaning up workspace...'

            cleanWs()
        }
    }
}
