pipeline {
    agent any

    environment {
        SERVER   = "192.168.96.132"
        APP_DIR  = "/var/www/my-website"
        SYNC_DIR = "/tmp/website-sync"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify') {
            steps {
                sh 'ls -l'
                sh 'pwd'
                sh 'whoami'
            }
        }

        stage('Prepare Server') {
            steps {
                sh """
                ssh jenkins@${SERVER} '
                    sudo mkdir -p ${APP_DIR}
                    sudo rm -rf ${APP_DIR}/*
                    sudo mkdir -p ${SYNC_DIR}
                    sudo chown jenkins:jenkins ${SYNC_DIR}
                    sudo rm -rf ${SYNC_DIR}/*
                '
                """
            }
        }

        stage('Sync Files from Jenkins') {
            steps {
                sh """
                rsync -av --delete \
                  --exclude='.git' \
                  ./ jenkins@${SERVER}:${SYNC_DIR}/
                """
            }
        }

        stage('Deploy Website') {
            steps {
                sh """
                ssh jenkins@${SERVER} '
                    sudo rm -rf ${APP_DIR}/*
                    sudo cp -r ${SYNC_DIR}/* ${APP_DIR}/
                    sudo chown -R appuser:appuser ${APP_DIR}
                '
                """
            }
        }

        stage('Enable Site') {
            steps {
                sh """
                ssh jenkins@${SERVER} '
                    sudo ln -sf /etc/nginx/sites-available/my-website /etc/nginx/sites-enabled/my-website
                    sudo rm -f /etc/nginx/sites-enabled/default
                '
                """
            }
        }

        stage('Reload Nginx') {
            steps {
                sh """
                ssh jenkins@${SERVER} '
                    sudo nginx -t
                    sudo systemctl reload nginx
                '
                """
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}

