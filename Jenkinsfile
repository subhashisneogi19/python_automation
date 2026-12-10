pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/subhashisneogi19/python_automation.git'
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

                    cd /var/www/python_automation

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
}