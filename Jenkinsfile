
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Python Version') {
            steps {
                bat 'python --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'python -m pip install -r requirements/ci.txt'
            }
        }

        stage('Check Dependencies') {
            steps {
                bat 'python -m pip check'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'python -m unittest discover -s tests -v'
            }
        }
    }

    post {
        success {
            echo 'All Flasky tests passed!'
        }
        failure {
            echo 'Build failed. Check the console output.'
        }
    }
}
