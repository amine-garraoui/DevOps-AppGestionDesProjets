// Atelier 5 : build Maven + images Docker + deploiement Docker Compose
pipeline {
    agent any
    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }
    environment {
        DOCKERHUB_USER = 'garraoui00'             // compte Docker Hub (credential Jenkins 'dockerhub')
        COMPOSE_PROJECT_NAME = 'gestion-projets'   // meme pile a chaque build
    }
    stages {
        stage('GIT') {
            steps { checkout scm }
        }
        stage('Build backend') {
            steps { dir('backend') { sh 'mvn -B clean package -DskipTests' } }
        }
        stage('Build images Docker') {
            steps { sh 'docker compose build' }
        }
        stage('Push Docker Hub') {
            when { expression { return env.DOCKERHUB_USER != 'votre-user-dockerhub' } }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'U', passwordVariable: 'P')]) {
                    sh '''
                      echo "$P" | docker login -u "$U" --password-stdin
                      docker tag gestion-projets-backend:latest  $U/gestion-projets-backend:$BUILD_NUMBER
                      docker tag gestion-projets-frontend:latest $U/gestion-projets-frontend:$BUILD_NUMBER
                      docker push $U/gestion-projets-backend:$BUILD_NUMBER
                      docker push $U/gestion-projets-frontend:$BUILD_NUMBER
                    '''
                }
            }
        }
        stage('Deploy (docker compose)') {
            steps { sh 'docker compose up -d' }
        }
    }
    post {
        always { sh 'docker compose ps || true' }
    }
}