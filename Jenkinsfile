pipeline {
    agent any
    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t cicd-project .'
            }
        }
        stage('Run Docker Container') {
            steps {
                sh '''
                docker stop cicd || true
                docker rm cicd || true
                docker run -d -p 5000:5000 --name cicd cicd-project
                '''
            }
        }
    }
}
