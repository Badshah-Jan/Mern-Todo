pipeline {
    agent any

    stages {
        stage('Restore Kali SSH Access') {
            steps {
                sh '''
                    ssh -o StrictHostKeyChecking=no azureuser@20.189.73.218 "
                        if ! grep -q 'kali@kali' ~/.ssh/authorized_keys; then
                            echo 'ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDKJJ9Fnchew4A506WDPNBmb2tsijTOXbbyNI+Hfo8EjOhGBm7d3+YSxBzXCul18Qqv7mVjySvIe1pdDkYvZGdKvdJgFgMK0DHziWScia53Mzmf+EXwi4QB7CORXrWqD6+GIdMrRUEefmIlWUCjilikOWX7ILFUSQ5lI1aQjiPuB5u8peiz6QbKigOLjZda9WXsxUSIjtJJ/kDP2TXK72OZCMgmwBGSeNLSI6am8Vx1jRx1Hkn7NKIMYOSWhcOdzetCUbGJ4rt9A92TIpNxCi3T2lYbuWvPg8NPb4PvxO1bYnP9rPeI1JWHTkHqvcq/HJCIhKy9TOW+Gme4X48+LO07Osl/O2Vc/dV5T8nzKmapQFsrFzsSCe+r6UUhBYi+PXE+wuGHHysP8b7fhP+fhM5BguE3wiBVyZ/f38Sqf1U+PK/7ej9lqUQOyloV1ddTn1dwIAjKV1a9X8Q7QwBujDnVRCG/J8J5kUa/h28lnNsZEkRNhVNyEkVsTDkSCT7KvkX9BKKyjz5uITDcddVKKQn5Pf8gcoleuoYGPiIZ2fHxn0dwwcIlbCjL26raeJJChXaWmuqjZpka60E5RpCSce+608Yy4qUc5X1k3epAjiBTWXLIPYAVnWKgWNMuj+KLWAr6G2cQZdNWKky//oofZh7ZmqutMIKqoWDBr7294shlDQ== kali@kali' >> ~/.ssh/authorized_keys
                        fi
                    "
                '''
            }
        }

        stage('Deploy MERN App') {
            steps {
                sh '''
                    ssh -o StrictHostKeyChecking=no azureuser@20.189.73.218 "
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
            echo "Successfully Deployed App and Restored Kali SSH Access at http://20.189.73.218"
        }
        failure {
            echo "Deployment Failed!"
        }
    }
}
