pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "yourdockerhubusername/devops-node-app"
    }

    stages {

        stage('Install') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE .'
            }
        }
    }
}
