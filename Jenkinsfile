pipeline{
  agent any
  environment{
    REGISTRY="localhost:5000"
    IMAGE_NAME="student-demo-app"
  }
  stages{
    stage('1. checkout scm'){
      steps{
        checkout scm
      }
    }
    stage('2. application build and test'){
      steps{
        echo "Verifying python synatax..."
        bat '"C:\\Users\\manasvi\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m py_compile app.py'
      }
    }
    stage('3. build and test docker image'){
      steps{
        echo "Building image tagged with Build......"
        bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
      }
    }
    stage('4.push the image'){
      steps{
        echo "running application to  local regsitry"
        bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
        bat " docker push ${REGISTRY}/${IMAGE_NAME}:latest"
      }
    }
  }
  post{
    success{
      echo "pipeline successeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is added to local registry"
    }
  }
}
