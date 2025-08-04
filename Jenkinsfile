// SubPipeline/Jenkinsfile

pipeline {
    agent any

    parameters {
        string(name: 'APP_NAME', defaultValue: '', description: 'The name of the application to build.')
    }

    stages {
        stage('Sub-Build') {
            steps {
                echo "Starting sub-pipeline for application: ${params.APP_NAME}"
                // Add your actual build logic here
                sh 'echo "Simulating a build for ${params.APP_NAME}..."'
                sh 'sleep 10'
                echo "Sub-pipeline build complete!"
            }
        }
    }
}
