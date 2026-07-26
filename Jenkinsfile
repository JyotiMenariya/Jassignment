pipeline {
  agent any 
  parameters {
    choice(
      name: 'ENVIRONMENT',
      choices: ['staging', 'production']
    )
  }

  stages {
    stage('Build') {
      steps {
        echo 'BUILDING THE PROJECT'
      }
    }
     stage('Test') {
       steps {
         echo 'RUNNING TESTS'
       }
     }
    stage('Deploy') {
      steps {
        echo "DEPLOYING TO ${params.ENVIRONMENT}"
      }
    }
  }
  post {
    success {
      echo 'EXECUTED SUCCESSFULLY'
    }
    failure {
      echo 'EXECUTION FAILED'
    }
  }
}
