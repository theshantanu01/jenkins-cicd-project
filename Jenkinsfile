pipeline {
    agent {
        label 'docker-agent'
    }

    environment {
        IMAGE_NAME = 'my-dockerhub-username/jenkins-cicd-project'
        IMAGE_TAG = "${BUILD_NUMBER}"
        DEPLOY_HOST = 'deploy-private-ip'
        CONTAINER_NAME = 'jenkins-app'
    }

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Fetching source code from GitHub'
                checkout scm
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'

                sh '''
                    test -s index.html
                    test -s Dockerfile
                    grep -q "Deployment Successful" index.html
                    echo "Application validation passed"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'

                sh '''
                    docker build -t $IMAGE_NAME:$IMAGE_TAG .
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        set +x

                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "$DOCKER_TOKEN" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push $IMAGE_NAME:$IMAGE_TAG

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy Application') {
            steps {
                echo 'Deploying application on EC2'

                sshagent(credentials: ['deployment-ssh']) {
                    sh '''
                        ssh -o BatchMode=yes ubuntu@$DEPLOY_HOST "
                            set -e

                            docker pull $IMAGE_NAME:$IMAGE_TAG

                            if docker container inspect $CONTAINER_NAME >/dev/null 2>&1; then
                                docker rm -f $CONTAINER_NAME
                            fi

                            docker run -d \
                                --name $CONTAINER_NAME \
                                --restart unless-stopped \
                                -p 80:80 \
                                $IMAGE_NAME:$IMAGE_TAG
                        "
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Checking application health'

                sshagent(credentials: ['deployment-ssh']) {
                    sh '''
                        ssh -o BatchMode=yes ubuntu@$DEPLOY_HOST '
                            curl -fsS --retry 5 --retry-connrefused \
                            --retry-delay 2 http://localhost \
                            > /dev/null
                        '
                    '''
                }

                echo 'Application is running successfully'
            }
        }
    }

    post {
        success {
            echo "Deployment successful: ${IMAGE_NAME}:${IMAGE_TAG}"
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }

        always {
            echo "Build Number: ${BUILD_NUMBER}"
            echo "Execution Node: ${NODE_NAME}"
            echo 'Pipeline execution completed'
        }
    }
}
