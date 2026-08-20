pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Checking HTML project...'
                bat 'dir'
                bat 'if exist index.html (echo index.html found) else (exit /b 1)'
            }
        }

        stage('Validate HTML') {
            steps {
                echo 'Validating index.html...'
                bat 'findstr /C:"<html>" index.html'
                bat 'findstr /C:"</html>" index.html'
                bat 'findstr /C:"<h1>" index.html'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'index.html', fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Lab 9 CI Pipeline completed successfully!'
        }

        failure {
            echo 'Lab 9 CI Pipeline failed.'
        }
    }
}
