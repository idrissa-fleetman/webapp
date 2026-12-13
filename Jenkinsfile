
pipeline {
    agent any

    stages {
        stage('Preparation') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Angular application...'
                sh 'docker build -t idrissakeitaa/webapp:${BUILD_NUMBER} .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push idrissakeitaa/webapp:${BUILD_NUMBER}
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withEnv(["KUBECONFIG=/var/jenkins_home/kube/config"]) {
                    sh '''
                        kubectl set image deployment/webapp webapp=idrissakeitaa/webapp:${BUILD_NUMBER} -n default
                        kubectl rollout status deployment/webapp -n default
                    '''
                }
            }
        }
    }
}
