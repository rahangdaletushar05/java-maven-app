pipeline {
    agent { label 'Tush-Agent' }

    environment {
        GIT_REPO   = "https://github.com/rahangdaletushar05/java-maven-app.git"
        APP_NAME   = "java-maven-app"
        IMAGE_NAME = "java-maven-app-image"
    }

    stages {

        stage("Checkout Code") {
            steps {
                git url: GIT_REPO , branch: "main"
            }
        }

        stage("Maven Build") {
            steps {
                sh """
                    mvn clean package -DskipTests=false
                """
            }
        }

        stage("Build Docker Image") {
            steps {
                sh """
                    docker build -t ${IMAGE_NAME}:latest .
                """
            }
        }

        stage("Run Container") {
            steps {
                sh """
                    docker stop java-app || true
                    docker rm java-app || true
                    docker run -d -p 8080:8080 --name java-app ${IMAGE_NAME}:latest
                """
            }
        }
    }

    post {
        success { echo "🚀 Deployment Successful!" }
        failure { echo "❌ Build Failed" }
    }
}
