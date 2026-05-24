pipeline {
    agent any 

    stages {
        stage('Fetch Code') {
            steps {
                echo 'Fetching the latest code from Git Repository...'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application...'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Unit Tests...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the application successfully! 🚀'
            }
        }
    }

    post {
        success {
            echo 'الـ Pipeline اشتغل كله تمام ونور أخضر يا هندسة! 🎉'
        }
        failure {
            echo 'للأسف الـ Pipeline ضرب في مرحلة ما.. راجع الـ Logs ❌'
        }
    }
}