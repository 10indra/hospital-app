pipeline {
  agent any

  environment {
    DOCKER_HOST = 'tcp://jenkins-docker:2375'
  }

  stages {

    stage('Checkout Source') {
      steps {
        echo 'Source code ready'
      }
    }

    stage('Build Docker Image') {
      steps {
        sh 'docker build -t hospital-app:latest .'
      }
    }

    stage('Deploy Application') {
      steps {
        sh '''
          docker rm -f hospital-app || true
          docker run -d \
            --name hospital-app \
            -p 8081:80 \
            hospital-app:latest
        '''
      }
    }
  }
}
