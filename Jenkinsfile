
pipeline {
    agent {
        docker {
            image 'python:3.11.9'
        }
    }

    environment {
        SERVER_NAME = 'localhost'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Python Version') {
            steps {
                sh 'python --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    export PYTHONUSERBASE=/tmp/python-user
                    python -m pip install --user -r requirements/ci.txt
                '''
            }
        }

        stage('Check Dependencies') {
            steps {
                sh 'python -m pip check'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'python -m unittest discover -s tests -v'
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
