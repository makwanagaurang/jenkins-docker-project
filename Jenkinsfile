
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
                sh 'docker build -t my-website .'
            }
        }

        stage('Deploy Website') {
            steps {
                sh 'docker rm -f nginx-web || true'
                sh 'docker run -d --name nginx-web -p 80:80 my-website'
            }
        }
    }
}
