pipeline {
  agent any
  stages {
    stage('Lint')  { steps { sh 'echo lint' } }
    stage('Test')  { steps { sh 'echo test' } }
    stage('Build') {
      steps {
        echo 'Building out/app.txt'
        sh '''
          set -eu
          mkdir -p out
          echo "artifact" > out/app.txt
        '''
        archiveArtifacts artifacts: 'out/*.txt'
      }
    }
    stage('Publish') { steps { sh 'echo publish' } }
  }
}
