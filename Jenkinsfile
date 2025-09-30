pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps {
        checkout scm
        ws(dir: 'tmp')
      }
    }

    stage('Build') {
      steps {
        sh 'mvn clean install'
      }
    }

    stage('Test') {
      post {
        failure {
          mail(to: 'team@example.com', subject: "Pipeline failed for ${env.JOB_NAME}", body: "Build failed for ${env.JOB_NAME} with build number ${env.BUILD_NUMBER}")
        }

      }
      steps {
        sh 'mvn test'
      }
    }

    stage('Build Docker Image') {
      steps {
        script {
          docker.build("$DOCKER_IMAGE:${env.BUILD_NUMBER}")
        }

      }
    }

    stage('Deploy') {
      steps {
        script {
          docker.image("$DOCKER_IMAGE:${env.BUILD_NUMBER}").push()
        }

      }
    }

  }
  environment {
    MAVEN_HOME = '/usr/local/maven'
    PATH = "$MAVEN_HOME/bin:$PATH"
    DOCKER_IMAGE = 'my-java-app'
  }
  post {
    always {
      mail(to: 'team@example.com', subject: "Pipeline completed for ${env.JOB_NAME}", body: "Build ${env.BUILD_NUMBER} completed for ${env.JOB_NAME}")
    }

  }
}