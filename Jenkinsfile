pipeline {
    agent {
        docker {
            image 'node:20'
        }
    }

    stages {
        stage('Test Docker Agent') {
            steps {
                sh 'echo Running inside Docker agent'
                sh 'node --version'
            }
        }
    }
}