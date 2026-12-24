pipeline{
    agent{
       label 'linux-lab'
    }
    parameters{
        string(name: 'OWNER',defaultValue: '')
        string(name: 'APP_PORT',defaultValue: '')
    }
    stages{
        stage('Checkout'){
            steps{
               checkout scm
               echo "Owner : ${params.OWNER}"
               echo "Application Port:${params.APP_PORT}"
               sh 'pwd'
               sh 'ls -la'
            }
        }
    }
}
