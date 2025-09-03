pipeline {
  agent any

  environment {
    IMAGE_NAME = "wedagerw/hello-app"       // Docker Hub repository name
    TAG        = "${env.BUILD_ID}"          // Unique tag per build
  }

  stages {
    stage('Checkout Code') {
      steps {
        echo "📥 Checking out source code from GitHub..."
        checkout([
          $class: 'GitSCM',
          branches: [[name: '*/main']],
          userRemoteConfigs: [[
            url: 'https://github.com/wedagerw/hello-app.git',
            credentialsId: 'github-creds'
          ]]
        ])
      }
    }

    stage('Build Docker Image') {
      steps {
        script {
          echo "🔧 Building Docker image: ${IMAGE_NAME}:${TAG}"
          def image = docker.build("${IMAGE_NAME}:${TAG}")
          echo "✅ Docker image built successfully with ID: ${image.id}"
        }
      }
    }

    stage('Push to Docker Hub') {
      steps {
        script {
          echo "📦 Authenticating with Docker Hub..."
          withDockerRegistry([credentialsId: 'docker-hub-creds']) {
            def image = docker.image("${IMAGE_NAME}:${TAG}")
            image.push()
            echo "🚀 Image pushed to Docker Hub: ${IMAGE_NAME}:${TAG}"
          }
        }
      }
    }
  }

  post {
    success {
      echo "🎉 Pipeline completed successfully!"
      cleanWs()
    }
    failure {
      echo "⚠️ Pipeline failed. Please review the logs above."
    }
  }
}
