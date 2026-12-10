pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout()
        buildDiscarder(logRotator(numToKeepStr: '5'))
    }

    triggers {
        pollSCM('* * * * *')
    }

    environment {
        PROJECT_PATH = '/var/www/python_automation'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                sh '''
                    test -f README.md
                    test -z "$(git ls-files -- venv .venv .env)"
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    set -eu

                    REVISION=$(git rev-parse HEAD)

                    cd "$PROJECT_PATH"

                    test "$(git branch --show-current)" = main
                    git diff --quiet
                    git diff --cached --quiet

                    git fetch origin main
                    git merge --ff-only --no-overwrite-ignore "$REVISION"

                    test "$(git rev-parse HEAD)" = "$REVISION"

                    echo "Deployment successful"
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline Successful'
        }

        failure {
            echo 'CI/CD Pipeline Failed'
        }
    }
}