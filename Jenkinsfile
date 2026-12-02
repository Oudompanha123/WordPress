pipeline {
    agent any

    triggers {
        githubPush()            // Step 2: start on every GitHub push
    }

    options {
        skipDefaultCheckout()   // we check out in our own stage
        disableConcurrentBuilds()
        timestamps()
    }

    stages {
        stage('Pull code') {    // Step 1
            steps {
                checkout scm
            }
        }

        stage('Deploy') {       // Step 3
            steps {
                bat 'docker compose -p wordpress up -d'
            }
        }

        stage('Verify') {
            steps {
                retry(36) {
                    sleep 5
                    bat 'curl -fsS -o NUL http://localhost:8085/'
                }
            }
        }
    }

    post {
        success {
            echo 'WordPress is live at http://localhost:8085'
        }
        failure {
            bat 'docker compose -p wordpress logs --tail 50'
        }
    }
}
