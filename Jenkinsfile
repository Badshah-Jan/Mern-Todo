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
                    # Puraane containers stop aur cleanup
                    docker compose down -v

                    # Naye images compile aur build
                    docker compose build

                    # Background (-d) me containers run karo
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
