pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                sh 'test -f README.md'
                echo 'README file found successfully'
            }
        }

        stage('Build') {
            steps {
                echo 'Build stage completed - demonstration'
            }
        }

        stage('Test') {
            steps {
                echo 'Test stage completed - demonstration'
            }
        }
    }

    post {
        success {
            echo 'Jenkins CI pipeline completed successfully'
        }
    }
}
