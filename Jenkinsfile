pipeline{
    agent any
    environment {
        AWS_ACCESS_KEY_ID = credentials ('AWS_Access_Key')
        AWS_SECRET_ACCESS_KEY = credentials ('AWS_Secret_Key')
        AWS_DEFAULT_REGION = 'us-east-1' 
      }

    stages {

        stage ('Terraform Initialization')
        {
            steps{
                script{
                
                sh 'terraform init'
                    
                }
            }
        }
        stage ('Infa Checks')
        {
            steps{
                script {
                    
                    sh 'terraform plan'
                    
                    input ( message: "Approve?" , ok:"proceed")
                    }  
                }
            
        }
        stage ('Create/Destroy EKS Cluster'){
            steps{
                script{
                    
                  sh 'terraform $action --auto-approve'
                    
                }
            }

        }
    }
}