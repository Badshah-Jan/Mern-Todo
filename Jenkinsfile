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
                // Agar Jenkins Credentials Manager mein SSH Key add ki hui hai to sshagent wrapper use hota hai
                sshagent(['azure-vm-ssh-key']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no azureuser@52.175.52.87 "
                            if [ ! -d mern-todo ]; then
                                git clone https://github.com/badshahjan/mern-todo.git mern-todo
                            fi
                            cd mern-todo
                            git pull origin main
                            docker compose up -d --build
                        "
                    '''
                }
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
