// Jenkinsfile
pipeline {
    agent any

    environment {
        // 设置环境变量
        MAVEN_HOME = '/usr/local/maven'
        PATH = "$MAVEN_HOME/bin:$PATH"
        DOCKER_IMAGE = 'my-java-app'
    }

    stages {
        stage('Checkout') {
            steps {
                // 从版本控制系统中拉取代码
                checkout scm
            }
        }

        stage('Build') {
            steps {
                // 使用 Maven 构建项目
                sh 'mvn clean install'
            }
        }

        stage('Test') {
            steps {
                // 运行单元测试
                sh 'mvn test'
            }
            post {
                // 测试失败时发送通知
                failure {
                    mail to: 'team@example.com',
                         subject: "Pipeline failed for ${env.JOB_NAME}",
                         body: "Build failed for ${env.JOB_NAME} with build number ${env.BUILD_NUMBER}"
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                // 构建 Docker 镜像
                script {
                    docker.build("$DOCKER_IMAGE:${env.BUILD_NUMBER}")
                }
            }
        }

        stage('Deploy') {
            steps {
                // 部署到测试环境
                script {
                    docker.image("$DOCKER_IMAGE:${env.BUILD_NUMBER}").push()
                }
                // 可以添加更多部署逻辑，例如部署到 Kubernetes 等
            }
        }
    }

    post {
        // 构建完成后发送通知
        always {
            mail to: 'team@example.com',
                 subject: "Pipeline completed for ${env.JOB_NAME}",
                 body: "Build ${env.BUILD_NUMBER} completed for ${env.JOB_NAME}"
        }
    }
}
