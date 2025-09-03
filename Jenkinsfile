pipeline {
  agent any

  environment {
    IMAGE_NAME = "wedagerw/hello-app"
    TAG = "latest"
  }

  stages {
    stage('Clone Repo') {
      steps {
        git 'https://github.com/wedagerw/hello-app.git'
      }
    }

    stage('Build Docker Image') {
      steps {
        script {
          docker.build("${IMAGE_NAME}:${TAG}")
        }
      }
    }

    stage('Push to Docker Hub') {
      steps {
        withDockerRegistry([credentialsId: 'docker-hub-creds']) {
          script {
            docker.image("${IMAGE_NAME}:${TAG}").push()
          }
        }
      }
    }
  }
}
