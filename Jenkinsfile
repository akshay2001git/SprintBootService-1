pipeline {

agent any

tools {

maven 'Maven'

}

environment {

IMAGE="akshay2001git/springboot:latest"

}

stages {

stage('Git Checkout') {

steps {

git 'https://github.com/akshay2001git/SprintBootService-1.git'

}

}

stage('Build') {

steps {

sh 'mvn clean package'

}

}

stage('Build Image') {

steps {

sh 'docker build -t $IMAGE .'

}

}

stage('Push Image') {

steps {

withDockerRegistry([credentialsId: 'dockerhub']) {

sh 'docker push $IMAGE'

}

}

}

stage('Deploy') {

steps {

sh 'kubectl apply -f k8s-manifests/springboot-deployment.yaml'

sh 'kubectl apply -f k8s-manifests/springboot-service.yaml'

}

}

}
