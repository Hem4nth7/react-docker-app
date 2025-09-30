pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Hem4nth7/react-docker-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("my-react-app")
                }
            }
        }

        stage('Run Docker Container') {
            steps {
                script {
                    docker.image("my-react-app").run("-d -p 3000:80 --name react-app")
                }
            }
        }
    }
}
