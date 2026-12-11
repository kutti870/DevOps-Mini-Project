pipeline {
    agent any

    environment {
        PYTHON = 'python'
    }

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }

        stage('Check Python') {
            steps {
                bat 'python --version'
                bat 'python -m pip --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing project dependencies'

                bat 'python -m pip install --upgrade pip'

                bat 'python -m pip install -r requirements.txt'

                bat 'python -m pip install pytest'
            }
        }

        stage('Verify Pytest') {
            steps {
                echo 'Checking Pytest installation'
                bat 'python -m pytest --version'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Running application tests'
                bat 'python -m pytest test_app.py -v'
            }
        }

        stage('Build Application') {
            steps {
                echo 'Building Flask application'
                bat 'python -m compileall -q .'
            }
        }

    }

    post {
        success {
            echo 'SUCCESS: CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'FAILURE: Pipeline failed. Check Console Output.'
        }

        always {
            echo 'Jenkins Pipeline Execution Completed.'
        }
    }
}