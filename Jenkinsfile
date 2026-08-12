pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
                // sh 'docker build -t my-app:latest .'
                echo 'docker build -t my-app:latest .'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                // sh 'echo "tests passed"'
                echo 'echo "tests passed"'
            }
        }
        stage('Push Image') {
            steps {
                echo 'Pushing Docker image...'
                // sh 'docker tag my-app:latest myrepo/my-app:latest'
                echo 'docker tag my-app:latest myrepo/my-app:latest'
                // sh 'docker push myrepo/my-app:latest'
                echo 'docker push myrepo/my-app:latest'
            }
        }
        stage('Deploy to Kubernets') {
            steps {
                echo 'kubectl set image deployment/my-nginx my-nginx=myrepo/my-app:latest'
                // sh 'kubectl set image deployment/my-nginx my-nginx=myrepo/my-app:latest'
                echo 'kubectl rollout status deployment/my-nginx'
                // sh 'kubectl rollout status deployment/my-nginx'
            }
        }
    }
}

/* The goal of the current project is just to prove that the pipline stages flow correctly from GitHub.
That's why I temporarily simulate the Docker commands. (Changing the 'sh' commands to 'echo') */
