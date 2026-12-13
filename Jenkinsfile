pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh 'echo "Hello from a pipeline"'
        sh 'uname -a'
      }
    }
    stage('Test') {
      steps {
        sh 'echo "running fake tests"'
        sh 'sleep 2'
      }
    }
  }
}
