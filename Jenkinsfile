
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Code has been checked out from GitHub'
            }
        }

        stage('Docker Check') {
            steps {
                bat 'where docker'
                bat 'docker --version'
                bat 'docker ps'
            }
        }

        stage('Build Image') {
            steps {
                bat 'docker build -t student-app -f sait-jenkins-demo-01/Dockerfile sait-jenkins-demo-01'
            }
        }

        stage('Stop Old Container') {
            steps {
                bat 'docker rm -f student-demo 2>NUL || exit /b 0'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker run -d -p 5001:5000 --name student-demo student-app'
            }
        }

        stage('Success') {
            steps {
                echo 'Application deployed successfully!'
            }
        }
    }
}
