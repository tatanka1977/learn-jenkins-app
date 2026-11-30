pipeline {
    agent any

    stages {
        stage('Run Tests') {
            parallel(
                'Test': {
                    stage('Test') {
                        agent {
                            docker {
                                image 'node:18-alpine'
                                reuseNode true
                            } 
                        }
                        steps {
                            sh '''
                                test -f build/index.html
                                npm test 
                            '''
                        }
                    }
                },
                'E2ETest': {
                    stage('E2ETest') {
                        agent {
                            docker {
                                image 'mcr.microsoft.com/playwright:v1.39.0-jammy'
                                reuseNode true
                            } 
                        }
                        steps {
                            sh '''
                                npm install serve
                                node_modules/.bin/serve -s build &
                                sleep 10
                                npx playwright test
                            '''
                        }
                    }
                }
            )
        }
    }
}

// commnet