pipeline {
    agent any

    stages {
        stage('Say Hello') {
            steps {
                echo "👋 Hello from Jenkins Pipeline!"
            }
        }
        stage('Print Date') {
            steps {
                bat 'echo Current date is: && date /T && time /T'
            }
        }
        stage('Run Python Script') {
            steps {
                bat 'python script.py'
            }
        }
        stage('End') {
            steps {
                echo "✅ Script finished!"
            }
        }
    }
}
