pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                git branch: 'main', credentialsId: 'tokyo', url: 'https://github.com/gunwant07/database-connection.git'
            }
        }

        stage('S') {
            steps {
                echo 'Listing files...'
                sh 'ls -la'
            }
        }

        stage('Sleep') {
            steps {
                sleep time: 5, unit: 'SECONDS'
            }
        }

        stage('Run') {
            steps {
                echo 'Running app.js from src folder...'
                sh 'node src/app.js'
            }
        }
    }
}
