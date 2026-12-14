
pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'JDK25'
    }

    stages {

        // Stage 1: Checkout source code
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/poorviprasanna05/ven.git',
                    credentialsId: 'Github-Token'

                echo 'Source code downloaded successfully'
            }
        }

        // Stage 2: Build the application
        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        // Stage 3: Execute test cases
        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }

        // Stage 4: Package the application
        stage('Package') {
            steps {
                bat 'mvn package'
            }
        }

        // Stage 5: Run the application
        stage('Run Application') {
            steps {
                bat 'mvn exec:java -Dexec.mainClass="com.example.app.App"'
            }
        }
    }
    post {
        success {
            echo 'BUILD SUCCESSFUL!'

            slackSend(
                channel: '#devops_gsec',
                message: "SUCCESS: ${JOB_NAME} Build #${BUILD_NUMBER}"
            )
        }

        failure {
            echo 'BUILD FAILED!'

            slackSend(
                channel: '#devops_gsec',
                message: "FAILED: ${JOB_NAME} Build #${BUILD_NUMBER}"
            )
        }
    }


}
