pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/ziazeshan141/python-flask-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t flaskapp .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh '''
                docker stop flaskapp || true
                docker rm flaskapp || true
                '''
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker run -d \
                --name flaskapp \
                -p 5000:5000 \
                flaskapp
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment Successful'
        }

        failure {
            echo 'Deployment Failed'
        }
    }
}