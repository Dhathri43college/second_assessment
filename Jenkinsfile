
pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    environment {
        SONAR_PROJECT_KEY = 'second-internals'
        SONAR_HOST_URL = 'http://localhost:9000'
    }

    stages {

        stage('SCM Synchronization') {
            steps {
                echo 'Pulling latest code from GitHub...'
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                echo 'Validating Maven project...'
                bat 'mvn -B -ntp validate'
            }
        }

        stage('Compilation & Automated Testing') {
            steps {
                echo 'Compiling Java code and running JUnit tests...'
                bat 'mvn -B -ntp clean package'
            }

            post {
                always {
                    echo 'Publishing JUnit test results...'
                    junit allowEmptyResults: true,
                          testResults: '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube analysis...'

                withSonarQubeEnv('SonarQube-Local') {
                    withCredentials([
                        string(
                            credentialsId: 'calculator1',
                            variable: 'SONAR_TOKEN'
                        )
                    ]) {
                        bat '''
                            mvn -B -ntp sonar:sonar ^
                            -Dsonar.projectKey=%SONAR_PROJECT_KEY% ^
                            -Dsonar.host.url=%SONAR_HOST_URL% ^
                            -Dsonar.token=%SONAR_TOKEN%
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Simple Calculator CI Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins Console Output.'
        }

        always {
            echo 'CI Pipeline execution completed.'
        }
    }
}
