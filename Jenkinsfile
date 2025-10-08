pipeline {
    agent any

    environment {
        NODE_HOME = 'C:\\Program Files\\nodejs'
        PATH = "${env.NODE_HOME};${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Fetching source code from GitHub...'
                checkout scm
            }
        }

        stage('Install dependencies') {
            steps {
                echo 'Installing npm dependencies...'
                bat 'npm ci'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Astro project...'
                bat 'npm run build'
            }
        }

        stage('Archive dist folder') {
            steps {
                echo 'Archiving production build...'
                archiveArtifacts artifacts: 'dist/**', fingerprint: true
            }
        }
    }

    post {
        success {
            echo "✅ Build successful at ${new Date()}"
        }
        failure {
            echo "❌ Build failed at ${new Date()}"
        }
    }
}
