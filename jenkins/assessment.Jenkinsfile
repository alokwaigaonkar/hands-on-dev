pipeline {
    agent { label 'linux-lab' }
 
    parameters {
        string(name: 'OWNER',defaultValue: '')
        string(name: 'APP_PORT',defaultValue: '')
    }
 
    stages {
    stage('Test'){
    steps{
                checkout scm
                echo "Owner: ${params.OWNER}"
                echo "Application Port: ${params.APP_PORT}"
    sh '''
                
                pwd
                ls -la
                '''
    }
    }
        stage('Checkout'){
            steps {
                sh '''
                python3 -m venv .venv
                . .venv/bin/activate
                pip install -r requirements.txt
                pip install pytest pytest-cov
                python -m pytest -v --cov=app --cov-report=term --cov-report=xml:coverage.xml
                ls -l coverage.xml
                '''
            }
        }
        stage('Package'){
        steps{
        sh '''
        ARTIFACT="sre-lab-${OWNER}-${BUILD_NUMBER}.tar.gz"
        tar -czf "$ARTIFACT" app.py requirements.txt Dockerfile
        sha256sum "$ARTIFACT" > "$ARTIFACT.sha256"
        ls -lh "$ARTIFACT" "$ARTIFACT.sha256"
        tar -tzf "$ARTIFACT"
        cat "$ARTIFACT.sha256"
        sha256sum -c "$ARTIFACT.sha256"
        '''
        }
        }
    }
}
