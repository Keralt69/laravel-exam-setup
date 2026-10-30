pipeline {
    agent any
    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/Keralt69/laravel-exam-setup.git'
            }
        }
        stage('Configure Environment') {
            steps {
                sh 'cp .env.example .env'
            }
        }
        stage('Build & Run Containers') {
            steps {
                sh 'docker compose down || true'
                sh 'docker compose up -d --build'
            }
        }
        stage('Setup Laravel & Database Migrations') {
            steps {
                sh 'sleep 15'
                sh 'docker exec laravel_app composer install'
                sh 'docker exec laravel_app php artisan key:generate'
                sh 'docker exec laravel_app chown -R www-data:www-data /var/www/storage /var/www/bootstrap/cache'
                sh 'docker exec laravel_app php artisan migrate --force'
            }
        }
        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                sh 'curl -I http://localhost:8000'
            }
        }
    }
}
