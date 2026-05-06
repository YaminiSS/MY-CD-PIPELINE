pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Pulling code from GitHub...'
                git branch: 'main', url: 'https://github.com/YaminiSS/my-jenkins-project.git'
            }
        }

        stage('Install') {
            steps {
                bat 'pip install -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                bat 'python -m pytest test_app.py -v'
            }
        }

        stage('Build') {
            steps {
                echo 'Build successful!'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                bat 'python app.py'
            }
        }

    }

    post {
        success { echo '✅ Deployed successfully!' }
        failure { echo '❌ Deployment failed!' }
    }
}
