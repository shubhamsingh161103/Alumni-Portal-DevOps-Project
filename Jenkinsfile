```groovy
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
                        -e USE_SQLITE=True \
                        -v alumni-data:/data \
                        --restart unless-stopped \
                        alumniconnect:1.0
                '''
            }
        }
    }
}
```
