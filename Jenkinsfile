pipeline {
    agent any

    tools {
        maven 'Maven3'
        jdk 'JDK17'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build & Test') {
            steps {
                sh 'mvn clean test -Dheadless=true'
            }
        }
        stage('Archive Reports') {
            steps {
                archiveArtifacts artifacts: 'target/surefire-reports/*', fingerprint: true
            }
        }
    }

    post {
        always {
            junit testResults: 'target/surefire-reports/testng-results.xml', allowEmptyResults: true
        }
    }
}
