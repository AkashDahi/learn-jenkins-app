pipeline {
    agent any
    // Stages define the sequence of tasks to be executed in the pipeline.
    environment {
        // Define environment variables that can be used throughout the pipeline.
        NETLIFY_SITE_ID = '9a4171cc-0985-4e9c-ba5e-841df44d9e06'
        NETLIFY_AUTH_TOKEN = credentials('netlify-token')
    }
    stages {
        stage('Build') {
            agent {
                docker {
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
        stage('Run Tests')
        {
            parallel {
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
                    post {
                        always {
                            junit 'jest-results/junit.xml'            
                        }
                    }
                }
                stage('E2E Tests') {
                    agent {
                        docker{
                            image 'mcr.microsoft.com/playwright:v1.66.0-noble'
                            reuseNode true
                        }
                    }
                    steps {
                        sh '''
                            npm install serve
                            node_modules/.bin/serve -s build &
                            sleep 20
                            npx playwright test --reporter=html
                        '''
                    }
                    post {
                        always {
                            publishHTML([allowMissing: false, alwaysLinkToLastBuild: false, icon: '', keepAll: false, reportDir: 'playwright-report', reportFiles: 'index.html', reportName: 'playwright HTML report', reportTitles: '', useWrapperFileDirectly: true])
                        }
                    }
                }
            }
        } 
        stage('Deploy') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                    args '-v /usr/local/share/ca-certificates/amdocsROOT.crt:/etc/ssl/certs/amdocsROOT.crt:ro'
                }
            }
            environment {
                NODE_EXTRA_CA_CERTS = '/etc/ssl/certs/amdocsRoot.crt'
            }
            steps {
                sh '''
                    echo "Deploying the application..."
                    # Add your deployment commands here
                    npm install netlify-cli
                    node_modules/.bin/netlify --version
                    echo "Deploying to Netlify site ID: $NETLIFY_SITE_ID"
                    node_modules/.bin/netlify status
                '''
            }
        }       
    }
}
