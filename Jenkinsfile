pipeline {
  agent any
  stages {
    stage('Lint')  { steps { sh 'echo lint' } }
    stage('Test')  { steps { sh 'echo test' } }
    stage('Build') {
      steps {
        sh 'echo building image'
        // Несколько шагов в одной стадии
        sh '''
          set -eu
          mkdir -p out
          echo "artifact" > out/app.txt
        '''
      }
    }
    stage('Publish') { steps { sh 'echo publish' } }
  }
}
