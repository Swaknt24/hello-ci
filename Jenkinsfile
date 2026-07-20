pipeline {
  agent any
  stages{
    stage('checkout') {
      steps{
        echo "Source code checked out"
      }
    }
    stage('Build') {
            steps {
                echo "Building application..."
            }
        }
    stage('Execute Script') {
            steps {
                sh './app.sh'
            }
        }
    stage('Testing') {
            steps {
                echo "Running tests..."
            }
        }
    stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'app.sh'
            }
        }

    }
  post {

        success {
            echo "CI Pipeline Completed Successfully"
        }

        failure {
            echo "CI Pipeline Failed"
        }

    }
}
        
