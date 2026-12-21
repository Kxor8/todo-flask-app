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


        }
        stage("Test")
        {

        }
        stage("Build & push image")
        {

        }
        stage("deploy")
        {

        }
    }
    post {
        always { echo "All the pipeline stages are completed"}
        failure { echo "The pipeline has failed, please check the logs"}
        success { echo "The stages of the pipeline are successfully completed" }
    }
}