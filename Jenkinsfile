pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                git branch: 'main', credentialsId: 'tokyo', url: 'https://github.com/gunwant07/hello-node.git'
            }
        }

        stage('List Files') {
            steps {
                echo 'Listing files in workspace...'
                sh 'ls -la'
            }
        }

        stage('Sleep') {
            steps {
                sleep time: 3, unit: 'SECONDS'
            }
        }

        stage('Run') {
            steps {
                echo 'Installing dependencies and running index.js...'
                sh '''
                    npm install
                    node index.js
                '''
            }
        }
    }
}
