pipeline {
    agent any

    environment {
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Maven') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw clean verify'
                }
            }
        }

        stage('Analyse SonarQube') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    withCredentials([string(
                        credentialsId: 'sonar-token',
                        variable: 'SONAR_TOKEN'
                    )]) {
                        dir('backend') {
                            sh '''
                                ./mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar \
                                -Dsonar.projectKey=DevOps-AppGestionDesProjets \
                                -Dsonar.login=$SONAR_TOKEN
                            '''
                        }
                    }
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                sh 'docker build -t gestion-projets-backend:1.0 ./backend'
                sh 'docker build -t gestion-projets-frontend:1.0 ./frontend'
            }
        }

        stage('Import Images into K3s') {
            steps {
                sh 'sudo -n /usr/local/sbin/import-project-images'
            }
        }

        stage('Deploy Kubernetes') {
            steps {
                sh 'kubectl rollout restart deployment/backend'
                sh 'kubectl rollout restart deployment/frontend'

                sh 'kubectl rollout status deployment/backend --timeout=180s'
                sh 'kubectl rollout status deployment/frontend --timeout=180s'
            }
        }
    }

    post {
        success {
            echo 'CI/CD terminé avec succès !'
        }

        failure {
            echo 'Le pipeline a échoué. Consultez la console Jenkins.'
        }
    }
}
