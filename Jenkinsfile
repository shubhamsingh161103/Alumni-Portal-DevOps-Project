pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t alumniconnect:1.0 .'
            }
        }

        stage('Deploy to EC2') {
            steps {
                sh '''
                    docker stop alumni-portal || true
                    docker rm alumni-portal || true

                    docker run -d \
                        --name alumni-portal \
                        -p 8000:8000 \
                        --env-file /home/ubuntu/Alumni-Protal-Devops/.env \
                        -v alumni-data:/data \
                        --restart unless-stopped \
                        alumniconnect:1.0
                '''
            }
        }
    }
}
