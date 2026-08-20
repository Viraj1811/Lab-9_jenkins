pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building HTML project...'
                sh 'ls -la'
                sh 'test -f index.html'
            }
        }

        stage('Validate HTML') {
            steps {
                echo 'Validating HTML file...'
                sh 'grep -q "<html" index.html'
                sh 'grep -q "</html>" index.html'
                sh 'grep -q "<h1>" index.html'
            }
        }

        stage('Archive') {
            steps {
                echo 'Archiving index.html...'
                archiveArtifacts artifacts: 'index.html', fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully!'
        }

        failure {
            echo 'CI Pipeline failed.'
        }
    }
}
