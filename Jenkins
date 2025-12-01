pipeline {
    agent any
    
    environment {
        AWS_REGION = 'us-east-1'  // Change to your region
        ECR_REGISTRY = '<your-account-id>.dkr.ecr.us-east-1.amazonaws.com'
        ECR_REPOSITORY = 'sample-app'
        ECS_CLUSTER = 'sample-cluster'
        ECS_SERVICE = 'sample-service'
        ECS_TASK_DEFINITION = 'sample-task'
        IMAGE_TAG = "${env.BUILD_NUMBER}"
        AWS_CREDENTIALS_ID = 'aws-credentials'
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build with BuildSpec') {
            steps {
                script {
                    // Read buildspec.yml and execute build commands
                    def buildspec = readYaml file: 'buildspec/buildspec.yml'
                    
                    // Execute pre_build commands
                    if (buildspec.phases.pre_build?.commands) {
                        echo "Executing pre_build commands..."
                        buildspec.phases.pre_build.commands.each { cmd ->
                            sh cmd
                        }
                    }
                    
                    // Execute build commands
                    if (buildspec.phases.build?.commands) {
                        echo "Executing build commands..."
                        buildspec.phases.build.commands.each { cmd ->
                            sh cmd
                        }
                    }
                    
                    // Execute post_build commands
                    if (buildspec.phases.post_build?.commands) {
                        echo "Executing post_build commands..."
                        buildspec.phases.post_build.commands.each { cmd ->
                            sh cmd
                        }
                    }
                }
            }
        }
        
        stage('Build Docker Image') {
            steps {
                script {
                    dockerImage = docker.build("${ECR_REPOSITORY}:${IMAGE_TAG}")
                }
            }
        }
        
        stage('Push to ECR') {
            steps {
                script {
                    withAWS(credentials: AWS_CREDENTIALS_ID, region: AWS_REGION) {
                        // Login to ECR
                        sh """
                            aws ecr get-login-password --region ${AWS_REGION} | \
                            docker login --username AWS --password-stdin ${ECR_REGISTRY}
                        """
                        
                        // Tag and push image
                        sh """
                            docker tag ${ECR_REPOSITORY}:${IMAGE_TAG} ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}
                            docker tag ${ECR_REPOSITORY}:${IMAGE_TAG} ${ECR_REGISTRY}/${ECR_REPOSITORY}:latest
                            docker push ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}
                            docker push ${ECR_REGISTRY}/${ECR_REPOSITORY}:latest
                        """
                    }
                }
            }
        }
        
        stage('Deploy to ECS') {
            steps {
                script {
                    withAWS(credentials: AWS_CREDENTIALS_ID, region: AWS_REGION) {
                        // Update ECS service to use new image
                        sh """
                            # Get current task definition
                            TASK_DEFINITION=\$(aws ecs describe-task-definition \
                                --task-definition ${ECS_TASK_DEFINITION} \
                                --query 'taskDefinition' --region ${AWS_REGION})
                            
                            # Create new task definition with updated image
                            NEW_TASK_DEF=\$(echo \$TASK_DEFINITION | jq --arg IMAGE "${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}" \
                                '.containerDefinitions[0].image = \$IMAGE | 
                                 del(.taskDefinitionArn, .revision, .status, .requiresAttributes, .compatibilities, .registeredAt, .registeredBy)')
                            
                            # Register new task definition
                            NEW_REVISION=\$(aws ecs register-task-definition \
                                --cli-input-json "\$NEW_TASK_DEF" \
                                --region ${AWS_REGION} \
                                --query 'taskDefinition.revision' \
                                --output text)
                            
                            echo "New task definition revision: \$NEW_REVISION"
                            
                            # Update ECS service
                            aws ecs update-service \
                                --cluster ${ECS_CLUSTER} \
                                --service ${ECS_SERVICE} \
                                --task-definition ${ECS_TASK_DEFINITION}:\$NEW_REVISION \
                                --force-new-deployment \
                                --region ${AWS_REGION}
                            
                            echo "Service updated successfully"
                        """
                    }
                }
            }
        }
        
        stage('Wait for Deployment') {
            steps {
                script {
                    withAWS(credentials: AWS_CREDENTIALS_ID, region: AWS_REGION) {
                        sh """
                            aws ecs wait services-stable \
                                --cluster ${ECS_CLUSTER} \
                                --services ${ECS_SERVICE} \
                                --region ${AWS_REGION}
                            
                            echo "Deployment completed successfully!"
                        """
                    }
                }
            }
        }
    }
    
    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
        always {
            // Clean up Docker images
            sh 'docker image prune -f'
        }
    }
}