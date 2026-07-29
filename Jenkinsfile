pipeline {
    agent any

    environment {
        // Active Target Azure VMs (from Terraform output)
        DEPLOY_SERVER_IPS = '20.74.234.223 20.74.244.36'
        SSH_USER          = 'azureuser'
        SSH_CRED_ID       = 'azure-vm-ssh-key' // Jenkins Credentials ID
        REPO_URL          = 'https://github.com/Badshah-Jan/Mern-Todo.git'
    }

    stages {
        stage('Checkout Code') {
            steps {
                echo '=== Fetching Repository Code ==='
                checkout scm
            }
        }

        stage('Deploy MERN App to All Azure VMs') {
            steps {
                echo "=== Deploying to All Target VMs: ${DEPLOY_SERVER_IPS} ==="
                
                // Native credentials binding (No sshagent plugin required)
                withCredentials([sshUserPrivateKey(credentialsId: SSH_CRED_ID, keyFileVariable: 'KEY_PATH')]) {
                    sh '''
                        for IP in $DEPLOY_SERVER_IPS; do
                            echo "=========================================="
                            echo "🚀 Deploying to Target VM: $IP"
                            echo "=========================================="
                            
                            ssh -i $KEY_PATH -o StrictHostKeyChecking=no ${SSH_USER}@$IP "
                                echo 'Connected to Target VM successfully!'
                                mkdir -p ~/app && cd ~/app
                                
                                if [ ! -d .git ]; then
                                    git clone ${REPO_URL} .
                                else
                                    git pull origin main
                                fi
                                
                                docker compose down || true
                                docker compose up -d --build
                                echo 'Active Containers on '$IP':'
                                docker ps
                            "
                        done
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "🎉 SUCCESS: MERN App Live on all Target VMs!"
            echo "1. http://20.74.234.223"
            echo "2. http://20.74.244.36"
        }
        failure {
            echo "❌ FAILURE: Deployment failed on one or more VMs. Check logs."
        }
    }
}
