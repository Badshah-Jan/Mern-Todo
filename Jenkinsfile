pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                echo 'Fetching repository code...'
                checkout scm
            }
        }

        stage('Deploy MERN App Locally') {
            steps {
                sh '''
                    echo "Deploying MERN Todo App directly on this VM..."
                    docker compose down || docker-compose down || true
                    docker compose up -d --build || docker-compose up -d --build
                '''
            }
        }
    }

    post {
        success {
            echo "Successfully Deployed App locally on this VM!"
        }
        failure {
            echo "Deployment Failed!"
        }
    }
}
