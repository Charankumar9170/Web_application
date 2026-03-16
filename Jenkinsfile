pipeline {
    agent any

    stages {
        stage('Clone Code') {
            steps {
                git branch: 'main', url: 'https://github.com/Charankumar9170/Web_application.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    sudo scp -i /var/lib/jenkins/app_kp.pem /var/lib/jenkins/workspace/web_applicaiton/target/web-apps.war ubuntu@51.20.6.155:/var/lib/tomcat10/webapps/
        '''
            }
        }
    }
}
