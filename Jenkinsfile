pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                bat 'javac Calculator.java CalculatorTest.java'
            }
        }
        stage('Test') {
            steps {
                bat 'java CalculatorTest'
            }
        }
        stage('Package') {
            steps {
                bat 'jar cfe calculator.jar Calculator Calculator.class'
            }
        }
        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'calculator.jar',
                                 fingerprint: true
            }
        }
    }
}
