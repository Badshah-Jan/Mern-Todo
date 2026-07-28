pipeline {
    agent any

    environment {
        DEPLOY_SERVER_IP = '20.74.244.184'
        SSH_USER         = 'azureuser'
        SSH_CRED_ID      = 'azure-vm-ssh-key'
        REPO_URL         = 'https://github.com/Badshah-Jan/Mern-Todo.git'
    }

    stages {
        stage('Checkout Code') {
            steps {
                echo '=== Fetching Repository Code ==='
                checkout scm
            }
        }

        stage('Deploy MERN App to Remote Azure VM') {
            steps {
                echo "=== Deploying to Remote Target VM (${DEPLOY_SERVER_IP}) ==="
                sshagent([SSH_CRED_ID]) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no ${SSH_USER}@${DEPLOY_SERVER_IP} "
                            echo 'Connected to Remote Azure VM successfully!'
                            mkdir -p ~/app && cd ~/app
                            
                            if [ ! -d .git ]; then
                                git clone ${REPO_URL} .
                            else
                                git pull origin main
                            fi
                            
                            docker compose down || true
                            docker compose up -d --build
                            docker ps
                        "
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "🎉 SUCCESS: MERN App Live on http://${DEPLOY_SERVER_IP}"
        }
        failure {
            echo "❌ FAILURE: Deployment failed. Check logs."
        }
    }
}
