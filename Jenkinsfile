pipeline {
  agent any

  environment {
    DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds')
    IMAGE_NAME = "mydocker691/mini-banking-app"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build Docker') {
      steps {
        sh 'docker build -t ${IMAGE_NAME}:$BUILD_NUMBER .'
      }
    }

    stage('Push Docker') {
      steps {
        sh "echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin"
        sh 'docker push ${IMAGE_NAME}:$BUILD_NUMBER'
      }
    }

    stage('Deploy') {
      steps {
        sh "docker rm -f mini-banking-app || true"
        sh "docker run -d --name mini-banking-app -p 5000:5000 ${IMAGE_NAME}:$BUILD_NUMBER"
      }
    }
  }
}

