pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/chetannada/MERN-Todo.git'
            }
        }

        stage('Build & Deploy Stack') {
            steps {
                sh '''
                    docker compose down -v
                    docker compose build --no-cache
                    docker compose up -d
                '''
            }
        }
    }

    post {
        success {
            echo '✅ Deployment Successful via Jenkins!'
        }
        failure {
            echo '❌ Deployment Failed. Check Console Logs.'
        }
    }
}
