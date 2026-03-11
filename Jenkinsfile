pipeline {
  agent any

  stages {
    stage('Clone') {
      steps {
        git url: 'https://github.com/CHETHAN-18/jenkins_simple',
        branch: 'main'
      }
    }

    stage('Run Script') {
      steps {
        sh 'chmod +x script.sh'
        sh './script.sh'
      }
    }
  }
}
