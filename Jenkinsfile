pipeline {
  agent any
  stages {
    stage("Checkout pipeline.")
    steps {
      echo "Pipeline initialized."
      checkout scm
    }
    stage("Build and test")
    steps {
      echo "Pipeline initializing..."
      bat "Pipeline initialized"
    }
    stage("Run application")
    steps{
      echo "Pipeline verifying..."
      bat "Pipeline Run"
    }
  }
  post{
    success{
      echo "Jenkins build successfully!"
    }
    failure {
      echo "Jenkins build failure."
    }
  }
}
