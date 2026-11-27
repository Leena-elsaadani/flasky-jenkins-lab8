
pipeline {
    agent {
        docker {
            image 'python:3.11.9'
        }
    }

    environment {
        SERVER_NAME = 'localhost'
        PYTHONUSERBASE = '/tmp/python-user'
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
                    python -m pip install --user -r requirements/ci.txt
                '''
            }
        }

        stage('Check Dependencies') {
            steps {
                sh 'python -m pip check'
            }
        }

        stage('Lint & Static Analysis') {
            steps {
                
                sh '''
                    export XDG_CACHE_HOME=/tmp/.cache
                    mkdir -p "$XDG_CACHE_HOME"

                    python -m pip install --user pylint bandit

                    python -m pylint app --exit-zero > pylint-report.txt || true

                    python -m bandit -r app -f json -o bandit-report.json || true
                '''

            }
            post {
                always {
                    archiveArtifacts artifacts: 'pylint-report.txt, bandit-report.json',
                                    allowEmptyArchive: true
                }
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
