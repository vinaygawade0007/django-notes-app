@Library("Shared") _

pipeline {

    agent { label "vinod" }

    stages {

        stage("Hello") {
            steps {
                script {
                    hello()
                }
            }
        }

        stage("code") {
            steps {
                script {
                    clone("https://github.com/vinaygawade0007/django-notes-app.git", "dev")
                }
            }
        }

        stage("Build") {
            steps {
                script {
                    docker_build("notes-apps", "latest", "vinaygawade00007")
                }
            }
        }

        stage("Push to Dockerhub") {
            steps {
                script {
                    docker_push("notes-apps", "latest", "vinaygawade00007")
                }
            }
        }

        stage("Deploy") {
            steps {
                echo "This is deploying the code"
                sh "docker compose down && docker compose up -d"
            }
        }
    }
}
