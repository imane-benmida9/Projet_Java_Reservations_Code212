
pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verification Maven') {
            steps {
                bat 'mvn -B clean verify'
            }
        }
    }
}
