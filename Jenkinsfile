pipeline {
    agent any  
        tools {
        maven 'Maven' 
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'master', url: 'https://github.com/vaishnavim1121/MavenTest.git'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean package'  
            }
        }
        stage('Test') {
            steps {
                sh 'mvn test'  
            }
        }           
        stage('Run Application') {
            steps {
                sh 'java -jar target/MavenTest-1.0-SNAPSHOT.jar'
            }
        }
    }
    post {
        success {
            echo 'Build successful!'
        }
        failure {
            echo 'Build failed!'
        }
    }
}
