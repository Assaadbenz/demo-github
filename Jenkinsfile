pipeline {
    agent none
    options { disableConcurrentBuilds() }
    stages {
        stage('Recette') {
            agent any
            steps { bat 'echo Deploiement en recette' }
        }
        stage('Production') {
            input {
                message 'Deployer en production ?'
                ok 'Valider'
                submitter 'a_benz'
            }
            agent any
            steps { bat 'echo Deploiement en production' }
        }
    }
}
