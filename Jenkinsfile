#! /usr/bin/env groovy
@Library('Jenkins-shared-library')_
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
                        docker_build()
                    }
            }

        }
        stage("Test")
        {
            steps{
                    script{
                         app_test()
                    }
            }

        }
        stage("Push image")
        {
            steps{
                script {
                    docker_push()
                }
            }

        }
        stage("deploy")
        {
            steps{
                    script {
                   docker_run()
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
