pipeline {
    agent any 

    tools {
        // لو الأبلكيشن جافا وبيستخدم Maven، بنعرف الأداة هنا عشان جنكينز ينزلها
        maven 'maven-3.9' 
    }

    stages {
        stage('Fetch Code') {
            steps {
                echo 'Fetching the latest code from Git Repository...'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application...'
                // هنا بنكتب أمر بناء الكود، مثلاً لو جافا:
                // sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Unit Tests...'
                // هنا بنشغل التيست للتأكد إن مفيش حاجة ضاربة:
                // sh 'mvn test'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the application successfully! 🚀'
                // هنا بنكتب أمر التشيغل أو الرفع النهائي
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