pipeline {
    agent {
        label 'ubuntu-wsl'
    }

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build frontend') {
            steps {
                sh 'npm ci'
                sh 'npm run build'
            }
        }

        stage('Deploy frontend to Vercel') {
            steps {
                withCredentials([
                    string(credentialsId: 'vercel-token', variable: 'VERCEL_TOKEN'),
                    string(credentialsId: 'vercel-org-id', variable: 'VERCEL_ORG_ID'),
                    string(credentialsId: 'vercel-project-id', variable: 'VERCEL_PROJECT_ID')
                ]) {
                    sh '''
                        set +x
                        npx --yes vercel@latest pull --yes --environment=production
                        npx --yes vercel@latest build --prod
                        npx --yes vercel@latest deploy --prebuilt --prod --yes
                    '''
                }
            }
        }
    }
}
