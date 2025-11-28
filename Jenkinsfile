pipeline {
  agent any
  tools {
    maven 'Maven 3.8.6'  // 👈 make sure you added this tool name in Jenkins Global Tool Config
  }
  stages {
    stage('Checkout') {
      steps {
        echo '🔄 Checking out code...'
        checkout scm
      }
    }
    stage('Build') {
      steps {
        echo '🏗️ Building project...'
        sh 'mvn -B -DskipTests package'
      }
    }
    stage('Test') {
      steps {
        echo '🧪 Running tests...'
        sh 'mvn test'
      }
    }
  }
}

