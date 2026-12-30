
pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '232680382629'
        ECR_REGISTRY = '232680382629.dkr.ecr.ap-south-1.amazonaws.com'
        ECR_REPOSITORY = 'petclinic-project'
        IMAGE_TAG = "${BUILD_NUMBER}"
        JAVA_HOME = '/usr/lib/jvm/java-17-openjdk-amd64'
        PATH = "${JAVA_HOME}/bin:${env.PATH}"
    }

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                sh '''
                    chmod +x mvnw
                    ./mvnw clean verify
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG} .
                '''
            }
        }

        stage('ECR Login') {
            steps {
                sh '''
                    aws ecr get-login-password --region ${AWS_REGION} |
                    docker login --username AWS --password-stdin ${ECR_REGISTRY}
                '''
            }
        }

        stage('Push Image to ECR') {
            steps {
                sh '''
                    docker push ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}
                '''
            }
        }

        stage('Update GitOps Repository') {
            steps {
                withCredentials([
                    gitUsernamePassword(
                        credentialsId: 'Github',
                        gitToolName: 'Default'
                    )
                ]) {
                    sh '''
                        set -e

                        rm -rf petclinic-gitops

                        git clone https://github.com/arkanexgentechnologies/petclinic-gitops.git

                        cd petclinic-gitops

                        sed -i -E \
                        "s|(image: ${ECR_REGISTRY}/${ECR_REPOSITORY}:)[^[:space:]]+|\\1${IMAGE_TAG}|" \
                        kubernetes/petclinic/deployment.yaml

                        echo "Updated deployment image:"
                        grep "image:" kubernetes/petclinic/deployment.yaml

                        git config user.name "Jenkins"
                        git config user.email "jenkins@localhost"

                        git add kubernetes/petclinic/deployment.yaml

                        if ! git diff --cached --quiet; then
                            git commit -m "Update PetClinic image to ${IMAGE_TAG}"
                            git push origin main
                        else
                            echo "No GitOps changes to commit"
                        fi
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout ${ECR_REGISTRY} || true'
        }

        success {
            echo 'PetClinic CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}

