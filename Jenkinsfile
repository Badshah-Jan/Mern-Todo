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
                    echo "Executing Docker on Host Machine..."
                    ssh -o StrictHostKeyChecking=no azureuser@172.17.0.1 "
                        cd /var/jenkins_home/workspace/MERN-TODO || cd ~/mern-todo || exit 1
                        sudo docker compose down || sudo docker-compose down || true
                        sudo docker compose up -d --build || sudo docker-compose up -d --build
                    " || sh '''
                        echo "Fallback: Trying direct host socket call..."
                        /usr/bin/docker compose up -d --build || /usr/bin/docker-compose up -d --build
                    '''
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
