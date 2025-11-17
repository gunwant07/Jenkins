pipeline {
    agent any

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main', credentialsId: 'tokyo', url: 'https://github.com/gunwant07/database-connection.git'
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
                echo 'Sleeping for 5 seconds...'
                sleep time: 5, unit: 'SECONDS'
            }
        }

        stage('Run index.js') {
            steps {
                echo 'Running index.js...'
                sh 'node index.js'
            }
        }
    }
}
