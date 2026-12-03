pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Simulating project build'
                writeFile file: 'build-result.txt', text: readFile('README.md')
            }
        }

        stage('Test') {
            steps {
                script {
                    if (!readFile('build-result.txt').trim()) {
                        error('Build result is empty')
                    }
                }
                echo 'Build test passed'
            }
        }

        stage('Deploy to Staging') {
            steps {
                writeFile file: 'staging.txt', text: readFile('build-result.txt')
                echo 'Staging deployment simulated'
            }
        }

        stage('Smoke Test and Approval') {
            steps {
                script {
                    if (readFile('staging.txt') != readFile('build-result.txt')) {
                        error('Staging copy differs from the build result')
                    }
                }
                input message: 'Deploy to production?', ok: 'Deploy'
            }
        }

        stage('Deploy to Production') {
            steps {
                writeFile file: 'production.txt', text: readFile('staging.txt')
                archiveArtifacts artifacts: 'production.txt'
                echo 'Production deployment simulated'
            }
        }
    }
}
