pipeline {
    agent any

    stages {
        // 1. Récupérer les dernières images
        stage('Pull') {
            steps {
                sh 'docker compose pull'
            }
        }

        // 2. Lancer les conteneurs
        stage('Deploy') {
            steps {
                sh 'docker compose up -d'
                sh 'docker compose ps'
            }
        }
    }
}