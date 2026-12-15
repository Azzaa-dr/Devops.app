
pipeline {
    agent any

    stages {

        stage('1 - GitHub Checkout') {
            steps {
                checkout scm
            }
        }

       
stage('2 - Backend Build & Test') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'mysql-db-credentials',
                usernameVariable: 'DB_USERNAME',
                passwordVariable: 'DB_PASSWORD'
            )
        ]) {
            dir('backend') {
                sh 'mvn clean verify'
            }
        }
    }
}


        stage('3 - Frontend Build') {
            steps {
                dir('frontend') {
                    sh 'npm install'
                    sh 'npm run build'
                }
            }
        }

        stage('4 - Archive Backend') {
            steps {
                archiveArtifacts artifacts: 'backend/target/*.jar',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully!'
        }
        failure {
            echo 'CI Pipeline failed!'
        }
    }
}
