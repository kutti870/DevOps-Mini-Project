pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/kutti870/DevOps-Mini-Project.git'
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
                echo 'Application build completed successfully!'
            }
        }
    }
}