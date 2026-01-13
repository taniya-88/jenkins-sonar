pipeline {
    agent any

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main', credentialsId: 'b95957f8-46b4-4720-a889-6741467f66e6', url: 'https://github.com/taniya-88/kiit-demo-ts.git'
            }
        }
        
        stage('Test'){
            steps{
                sh 'mvn test'
            }
        }
        
        stage('package'){
            steps{
                sh 'mvn package'
            }
        }

        stage('sonarQ'){
            steps{
                withSonarQubeEnv('sonarQ') {
                    sh 'mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar'
                }
            }
        }
    }
}
