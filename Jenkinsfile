pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Deploy to Terraform Azure VM') {
            steps {
                sh '''
                    ssh -o StrictHostKeyChecking=no azureuser@52.175.52.87 "
                        if [ ! -d mern-todo ]; then
                            git clone https://github.com/Badshah-Jan/Mern-Todo.git mern-todo
                        fi
                        cd mern-todo
                        git pull origin main
                        docker-compose up -d --build
                    "
                '''
            }
        }
    }

    post {
        success {
            echo "Successfully Deployed to Terraform Azure VM at http://52.175.52.87"
        }
        failure {
            echo "Deployment Failed!"
        }
    }
}
