pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git 'https://github.com/YOUR_USERNAME/devops-monitoring-dashboard.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'pip3 install -r microservice-a/requirements.txt'
            }
        }

        stage('Deploy Microservice A') {
            steps {
                sh 'nohup python3 microservice-a/app.py &'
            }
        }
    }
}
