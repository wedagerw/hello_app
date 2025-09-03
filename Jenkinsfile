pipeline {
  agent any

  environment {
    IMAGE_NAME = "wedagerw/hello-app"       // Docker Hub repo name
    TAG = "${env.BUILD_ID}"                 // Unique tag per build
  }

  stages {
    stage('Checkout Code') {
      steps {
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
      echo "🔧 Starting Docker build: ${IMAGE_NAME}:${TAG}"
      def image = docker.build("${IMAGE_NAME}:${TAG}")
      echo "✅ Docker image built successfully: ${image.id}"
    }
  }
}

stage('Push to Docker Hub') {
  steps {
    script {
      echo "📦 Preparing to push image to Docker Hub..."
      withDockerRegistry([credentialsId: 'docker-hub-creds']) {
        def image = docker.image("${IMAGE_NAME}:${TAG}")
        image.push()
        echo "🚀 Image pushed: ${IMAGE_NAME}:${TAG}"
      }
    }
  }
}


