pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo 'Building the Recipe Book website...'
                // No real build needed for static site but you can add commands here if needed
            }
        }
        stage('Archive') {
            steps {
                archiveArtifacts artifacts: '**/*.html, **/*.css', fingerprint: true
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying the Recipe Book website...'
                // Customize this step for your deployment method, e.g.:
                // sh 'scp -r * user@server:/var/www/recipebook/'
            }
        }
    }
}
