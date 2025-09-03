pipeline {
  agent any

  environment {
    IMAGE_NAME = "wedagerw/hello-app"   // Docker Hub repo name
    TAG = "latest"                      // Image tag
  }

  stages {
    stage('Checkout Code') {
      steps {
        // Use Git credentials if needed (for private repos)
        git url: 'https://github.com/wedagerw/hello-app.git', credentialsId: 'github-creds'
      }
    }

    stage('Build Docker Image') {
      steps {
        script {
          echo "Building Docker image: ${IMAGE_NAME}:${TAG}"
          docker.build("${IMAGE_NAME}:${TAG}")
        }
      }
    }

    stage('Push to Docker Hub') {
      steps {
        script {
          echo "Pushing image to Docker Hub..."
          withDockerRegistry([credentialsId: 'docker-hub-creds']) {
            docker.image("${IMAGE_NAME}:${TAG}").push()
          }
        }
      }
    }
  }

  post {
    success {
      echo "✅ Build and push completed successfully!"
    }
    failure {
      echo "❌ Build failed. Check logs for details."
    }
  }
}
