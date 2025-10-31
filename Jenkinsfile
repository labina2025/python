pipeline {
    agent any
    
    environment {
        // Corrected variable name, removed '+', and used standard Groovy string
        DOCKER_IMAGE = 'hello-world-python:1.0'
    }

    stages {
        stage('Checkout') {
            steps {
                // Corrected syntax: replaced semicolon with colon and removed quotes around 'MAIN'
                git branch: 'main', url: 'https://github.com/labina2025/python.git'
            }
        }

        stage('Docker Build') {
            steps {
                script {
                    // Corrected function call and quotes
                    if (fileExists('Dockerfile')) {
                        echo 'Dockerfile found. Building image...'
                        // Corrected SH syntax to use standard Groovy environment variable access
                        sh "docker build -t ${DOCKER_IMAGE} ."
                    } else {
                        error 'Dockerfile not found! Please add a Dockerfile to the repository.'
                    }
                }
            }
        }
        
        stage('Docker Run') {
            steps {
                // Corrected and completed the Docker Run command
                echo 'Running Docker container...'
                sh "docker run --rm ${DOCKER_IMAGE}"
            }
        }
    }
}
