pipeline {
    agent any

    environment {
        GRADLE_OPTS = '-Dorg.gradle.daemon=false'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                bat '.\\gradlew.bat clean build -x test'
            }
        }

        stage('Test') {
            steps {
                bat '.\\gradlew.bat test'
            }
            post {
                always {
                    junit 'build/test-results/test/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                archiveArtifacts artifacts: 'build/libs/*.jar', fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Build succeeded — pipeline green.'
        }
        failure {
            echo 'Build failed — see console output and JUnit report.'
        }
    }
}