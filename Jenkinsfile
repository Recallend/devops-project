pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git(
                    url: 'https://github.com/Recallend/devops-project.git',
                    branch: 'main',
                    credentialsId: 'github-pat' // Use your Jenkins PAT credential ID
                )
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-app:latest .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 5000:5000 devops-app:latest'
            }
        }
    }
}
