pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'python -m pip install -r requirements.txt'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'python -m pytest test_app.py -v'
            }
        }

        stage('Build Application') {
            steps {
                bat 'python -m compileall -q .'
            }
        }

        stage('Check Docker') {
            steps {
                bat 'docker --version'
                bat 'docker info'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t devops-mini-project .'
            }
        }

    }

    post {
        success {
            echo 'SUCCESS: Jenkins CI/CD and Docker Build Completed!'
        }

        failure {
            echo 'FAILURE: Check Console Output.'
        }
    }
}