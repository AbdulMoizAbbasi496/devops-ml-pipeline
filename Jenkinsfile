pipeline {
    agent any

    environment {
        GITHUB_REPO = "https://github.com/AbdulMoizAbbasi496/devops-ml-pipeline.git"
        APP_IMAGE   = "ml-fastapi-app"
        APP_PORT    = "8000"
    }

    stages {

        stage('Fetch Code from GitHub') {
            steps {
                echo 'Cloning repository...'
                git branch: 'main',
                    url: "${GITHUB_REPO}"
            }
        }

        stage('Train Model') {
            steps {
                echo 'Installing dependencies and training model...'
                sh '''
                    pip3 install --break-system-packages pandas numpy scikit-learn joblib 2>/dev/null || \
                    pip3 install pandas numpy scikit-learn joblib
                    python3 train.py
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh '''
                    docker build -t ${APP_IMAGE}:latest .
                '''
            }
        }

        stage('Run Docker Container') {
            steps {
                echo 'Stopping old container if exists, starting new one...'
                sh '''
                    docker stop ${APP_IMAGE} 2>/dev/null || true
                    docker rm ${APP_IMAGE} 2>/dev/null || true
                    docker run -d \
                        --name ${APP_IMAGE} \
                        -p ${APP_PORT}:8000 \
                        ${APP_IMAGE}:latest
                '''
            }
        }

        stage('Verify API') {
            steps {
                echo 'Waiting for API to start...'
                sh '''
                    sleep 5
                    curl -f http://localhost:8000/metrics
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully! API is live at http://44.212.91.126:8000/metrics'
        }
        failure {
            echo 'Pipeline failed. Check logs above.'
        }
    }
}