#! /usr/bin/env groovy
//@Library('')_
pipeline {
    agent {
        label 'linux-agent'
    }
    parameters {
        choice(name:'CodeCheckout',choices:['Yes','No'],description:'Flag for checking out code')

    }
    stages {
        stage("Checkout")
        {
            when {
                expression{
                    params.CodeCheckout=='Yes'
                }
            }
            steps{
                checkout scm
            }
        
        }
        stage("Build ")
        {
            steps{
                    script {
                        withCredentials([
                        usernamePassword(credentialsId:'docker-jenkins', usernameVariable:'DOCKER_USER',
                        passwordVariable:'DOCKER_PWD')
                    ])
                        {
                        sh 'docker build --check .'
                        sh 'docker build -t $DOCKER_USER/todo-flask-app:rel-1.0 .'
                        }
                    }
            }

        }
        stage("Test")
        {
            steps{
                    script{
                         sh '''
                            python3 -m venv .venv
                            .venv/bin/pip install -r requirements.txt pytest
                            .venv/bin/python -m pytest -q
                        '''
                    }
            }

        }
        stage("Push image")
        {
            steps{
                script {
                    withCredentials([
                        usernamePassword(credentialsId:'docker-jenkins', usernameVariable:'DOCKER_USER',
                        passwordVariable:'DOCKER_PWD')
                    ])
                    {
                        sh "echo $DOCKER_PWD | docker login -u $DOCKER_USER --password-stdin"
                        sh 'docker push $DOCKER_USER/todo-flask-app:rel-1.0'
                        sh 'docker pull $DOCKER_USER/todo-flask-app:rel-1.0'
                    }
                }
            }

        }
        stage("deploy")
        {
            steps{
                    script {
                   sh 'docker compose -f docker-compose.yml up --detach'
                }
            }
        }
    }
    post {
        always { echo "All the pipeline stages are completed"}
        failure { echo "The pipeline has failed, please check the logs"}
        success { echo "The stages of the pipeline are successfully completed" }
    }
}
