pipeline {
    agent any

    environment {
        IMAGE_NAME = 'flask-app'
        ZIP_FILE = 'flask-app.zip'
        UNZIP_DIR = 'unzipped'
    }

    stages {
        stage('Clone Repository') {
            steps {
                git url: 'https://github.com/gunwant07/python-flask.git'
            }
        }

        stage('Check Docker and Unzip') {
            steps {
                sh 'docker --version'
                sh 'unzip -v'
            }
        }

        stage('Unzip Source Code') {
            steps {
                sh '''
                    mkdir -p $UNZIP_DIR
                    unzip -o $ZIP_FILE -d $UNZIP_DIR
                '''
            }
        }

        stage('List Unzipped Files') {
            steps {
                sh 'ls -la $UNZIP_DIR'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME $UNZIP_DIR'
            }
        }
    }

    post {
        success {
            echo "✅ Docker image '$IMAGE_NAME' built successfully from flask-app.zip."
        }
        failure {
            echo "❌ Failed to build Docker image. Check if flask-app.zip contains a valid Dockerfile."
        }
    }
}
