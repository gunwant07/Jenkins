pipeline {
    agent any

    environment {
        IMAGE_NAME = 'flask-app'
        ZIP_FILE = 'flask-app.zip'
        UNZIP_DIR = 'unzipped'
        BUILD_CONTEXT = "${UNZIP_DIR}/flask-app"
    }

    stages {
        stage('Clone Repository') {
            steps {
                git url: 'https://github.com/gunwant07/python-flask.git', branch: 'master'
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
                sh 'ls -la $BUILD_CONTEXT'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME $BUILD_CONTEXT'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 5000:5000 --name flask-app-container $IMAGE_NAME'
            }
        }
    }

    post {
        success {
            echo "✅ Docker image '$IMAGE_NAME' built and container started successfully."
        }
        failure {
            echo "❌ Build failed. Check if '$ZIP_FILE' contains a valid Dockerfile inside '$BUILD_CONTEXT'."
        }
    }
}
