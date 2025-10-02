pipeline{
    agent any
    
    stages{
        stage('Checkout'){
            steps{
                git branch:'main',
                url:'https://github.com/vek422/campus-commune-client'
            }
        }
        stage("Install Dependencies"){
            steps{
                bat "npm install"
            }
        }
        stage("Build"){
            steps{
                bat 'npm run build'
            }
        }
    }
    post {
        success{
            echo "Build and Tests successfull"
        }
        failure{
            echo "Build failed"
        }
    }
}
