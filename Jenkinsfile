pipeline {
    // Use the 'php-agent' label defined in the Jenkins controller,
    // as specified in your lab assignment.
    // NOTE: For this pipeline to work, this agent must have
    // php, docker, and docker-compose installed.
    agent {
        label 'php-agent'
    }
    
    stages {
        // Stage 1: Lint PHP Files
        // Instead of 'Install Dependencies' (since you don't use Composer),
        // we'll check the syntax of all PHP files as a quality check.
        stage('Lint PHP Code') {
            steps {
                echo 'Checking PHP syntax...'
                // Find all .php files in your site directory and run the linter
                sh 'find mounts/site -name "*.php" -print0 | xargs -0 -n1 php -l'
            }
        }
        
        // Stage 2: Build and Start Application
        // This stage builds and starts your nginx, backend, and database containers.
        stage('Build and Start Services') {
            steps {
                echo 'Building and starting containers via docker-compose...'
                sh 'docker-compose up -d --build'
            }
        }
        
        // Stage 3: Run Smoke Test
        // Your lab mentions unit tests, but since this project doesn't have a
        // formal test suite (like PHPUnit), we'll run a "smoke test".
        // We check if the login page loads correctly.
        stage('Smoke Test') {
            steps {
                echo 'Running smoke test...'
                // Wait 10 seconds for the database and web server to fully initialize
                sh 'sleep 10'
                
                // Curl the index page and check for the word "Autentificare"
                // which is present in your 'index.php' file.
                // If grep doesn't find the text, it will exit with an error,
                // failing this stage.
                echo 'Checking if the index page loads...'
                sh 'curl -s http://localhost:80/index.php | grep "Autentificare"'
            }
        }
    }
    
    // The 'post' block runs after all stages
    post {
        // 'always' runs regardless of whether the pipeline succeeded or failed.
        // This is critical for cleaning up the running containers.
        always {
            echo 'Pipeline completed. Cleaning up services...'
            sh 'docker-compose down'
        }
        success {
            echo 'All stages completed successfully!'
        }
        failure {
            echo 'Errors detected in the pipeline.'
        }
    }
}