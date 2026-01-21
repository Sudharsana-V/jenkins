pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("add-app")
                }
            }
        }

        stage('Run Container') {
            steps {
                script {
                    docker.run("add-app")
                }
            }
        }
    }
}
