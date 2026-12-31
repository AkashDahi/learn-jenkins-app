pipeline {
    agent any
    // Stages define the sequence of tasks to be executed in the pipeline.
    stages {
        stage('Build') {
            agent {
                docker{
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    ls -lart
                    node --version
                    npm --version
                    npm ci
                    npm run build
                    echo "Build completed successfully."
                    ls -lart
                '''
            }
        }
        stage('Test') {
            agent {
                docker{
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    if [ -f build/index.html ]; then
                        echo "build/index.html exists."
                    else
                        echo "build/index.html was not found in the workspace." >&2
                        exit 1
                    fi

                    CI=true npm test -- --watchAll=false
                '''
            }
        }
    }

    post {
        always {
            junit 'test-results/junit.xml'
        }
    }
}
