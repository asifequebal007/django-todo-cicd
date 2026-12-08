@Library("shared") _ 
pipeline {
    agent { label 'nishu' }

    stages {
        stage("Hello"){
            steps{
                script{
                    hello()
                }
            }
        }

        stage('code') {
            steps {
                script{
                 clone("https://github.com/asifequebal007/django-todo-cicd.git","develop")
                }
            }
        }

        stage('building') {
            steps {
                script{
                 build("notes-app","latest","asifequebal007")
                }
            }
        }

        stage('Push to DockerHub') {
            steps {
                echo 'This is pushing the image to Docker Hub'

                withCredentials([usernamePassword(
                    credentialsId: 'dockerHubCred',
                    passwordVariable: 'dockerHubPass',
                    usernameVariable: 'dockerHubUser'
                )]) {
                    sh 'echo "$dockerHubPass" | docker login -u "$dockerHubUser" --password-stdin'
                    sh "docker image tag notes-app:latest ${env.dockerHubUser}/notes-app:latest"
                    sh "docker push ${env.dockerHubUser}/notes-app:latest"
                }
            }
        }

        stage('deploying') {
            steps {
                echo 'This is deploying the code'

                sh 'docker compose up -d'
            }
        }
    }
}
