
pipeline {
    agent {
        docker {
            image 'flasky-python-java:3.11.9'
        }
    }

    environment {
        SERVER_NAME = 'localhost'
        PYTHONUSERBASE = '/tmp/python-user'
        SONAR_USER_HOME = '/tmp/sonar'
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
                    python -m pip install --user coverage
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
                sh '''
                    python -m coverage run --source=app -m unittest discover -s tests -v

                    python -m coverage report

                    python -m coverage xml -o coverage.xml
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'coverage.xml',
                                allowEmptyArchive: true
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=flasky \
                            -Dsonar.projectName=Flasky \
                            -Dsonar.sources=app \
                            -Dsonar.tests=tests \
                            -Dsonar.python.coverage.reportPaths=coverage.xml \
                            -Dsonar.sourceEncoding=UTF-8
                        """
                    }
                }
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
