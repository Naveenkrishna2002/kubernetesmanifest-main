pipeline {
    agent any

    environment {
        REGISTRY = "naveenkrishna02"
        IMAGE_NAME = "test"
        GITHUB_CREDENTIALS = credentials('github-token')
    }

    parameters {
        string(name: 'docker_tag', defaultValue: 'latest', description: 'Docker image tag to deploy')
    }

    stages {
        stage('Clone Repository') {
            steps {
                git branch: 'main', url: 'https://github.com/Naveenkrishna2002/kubernetesmanifest-main.git'
            }
        }

        stage('Update Deployment File') {
            steps {
                script {
                    sh '''
                        echo "=== DEPLOYMENT FILE BEFORE UPDATE ==="
                        cat deployment.yaml

                        sed -i "s+${REGISTRY}/${IMAGE_NAME}:.*+${REGISTRY}/${IMAGE_NAME}:${docker_tag}+g" deployment.yaml

                        echo "=== DEPLOYMENT FILE AFTER UPDATE ==="
                        cat deployment.yaml
                    '''
                }
            }
        }

        stage('Commit and Push to GitHub') {
            steps {
                script {
                    sh '''
                        git config user.email "jenkins@example.com"
                        git config user.name "Jenkins Bot"
                        git add deployment.yaml
                        git commit -m "Update deployment image to ${REGISTRY}/${IMAGE_NAME}:${docker_tag} [Build #${BUILD_NUMBER}]"
                        git remote set-url origin https://${GITHUB_CREDENTIALS_USR}:${GITHUB_CREDENTIALS_PSW}@github.com/Naveenkrishna2002/kubernetesmanifest-main.git
                        git push origin main
                    '''
                }
            }
        }
    }

    post {
        failure {
            echo "Failed to update manifest! Check the Git credentials and repository URL."
        }
        success {
            echo "✓ Successfully updated deployment.yaml with image tag: ${docker_tag}"
        }
    }
}
