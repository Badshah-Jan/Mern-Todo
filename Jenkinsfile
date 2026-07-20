pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/Badshah-Jan/Mern-Todo.git'
            }
        }

        stage('Build & Deploy Stack') {
            steps {
                sh '''
                    # Stop compose stack
                    docker compose down -v --remove-orphans || true

                    # Force remove any existing container with same names to prevent conflicts
                    docker rm -f mongo_db backend_container frontend_container 2>/dev/null || true

                    # Rebuild images
                    docker compose build

                    # Launch stack in background
                    docker compose up -d
                '''
            }
        }
    }

    post {
        success {
            echo '✅ MERN Stack Deployed Successfully via Jenkins!'
        }
        failure {
            echo '❌ Deployment Failed. Check Console Logs.'
        }
    }
}
