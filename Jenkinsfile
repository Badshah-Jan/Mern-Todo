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
                    echo "Installing Docker CLI inside Jenkins container if missing..."
                    if ! command -v docker >/dev/null 2>&1; then
                        apt-get update && apt-get install -y docker.io docker-compose || true
                    fi

                    echo "Deploying MERN Todo App..."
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
