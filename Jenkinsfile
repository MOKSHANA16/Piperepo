pipeline {
    agent any

    stages {
        stage('build') {
            steps {
                echo "Hello build"
                sh 'hostname'
            }
        }
        stage('test') {
            steps {
                echo "Hello test"
                sh 'ls'
            }
        }
        stage('deploy') {
            steps {
                echo "Hello deploy"
                sh 'pwd'
            }
        }
    }
}
