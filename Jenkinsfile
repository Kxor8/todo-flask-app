#! /usr/bin/env groovy
//@Library('')_
pipeline {
    agent {
        label 'linux-agentbuild'
    }
    parameters {
        choice(name:'CodeCheckout',choices:['Yes','No'],description:'Flag for checking out code')

    }
    environment {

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
        stage("Build")
        {
            steps{
                    echo "Build"
            }

        }
        stage("Test")
        {
            steps{
                    echo "Test"
            }

        }
        stage("Build & push image")
        {
            steps{
                script {
                    withCredentials([
                        usernamePassword(credentialsId:'docker-jenkins', usernameVariable:'DOCKER_USER',
                        passwordVariable:'DOCKER_PWD')
                    ])
                    {
                        sh 'docker build -t todo-flask-app/todo-app:rel-1.0'
                        sh "echo $DOCKER_PWD | docker login -u $DOCKER_USER --password -stdin"
                        sh 'docker psuh todo-flask-app/todo-app:rel-1.0'
                    }
                }
            }

        }
        stage("deploy")
        {
            steps{
                    echo "Deploy"
            }
        }
    }
    post {
        always { echo "All the pipeline stages are completed"}
        failure { echo "The pipeline has failed, please check the logs"}
        success { echo "The stages of the pipeline are successfully completed" }
    }
}