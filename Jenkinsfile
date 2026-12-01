pipeline {
    agent any

    environment {
        PYTHON = 'C:\\Users\\hp\\AppData\\Local\\Programs\\Python\\Python311\\python.exe'
    }

    stages {
        stage('Nettoyage Workspace') {
            steps {
                deleteDir()
            }
        }

        stage('Clonage du code') {
            steps {
                checkout scm
            }
        }

        stage('Vérification Python') {
            steps {
                bat '%PYTHON% --version'
                bat '%PYTHON% -m pip --version'
            }
        }

        stage('Installation des dépendances') {
            steps {
                bat '%PYTHON% -m pip install -r requirements.txt'
            }
        }

        stage('Analyse qualité du code (Pylint)') {
            steps {
                bat '%PYTHON% -m pylint calculator.py --exit-zero'
            }
        }

        stage('Tests unitaires') {
            steps {
                bat '%PYTHON% -m pytest'
            }
        }

        stage('Création de l\'artefact') {
            steps {
                bat 'if exist Release rmdir /S /Q Release'
                bat 'if exist Release.zip del Release.zip'
                bat 'mkdir Release'
                bat 'copy calculator.py Release'
                bat 'copy test_calculator.py Release'
                bat 'copy requirements.txt Release'
                powershell 'Compress-Archive -Path Release\\* -DestinationPath Release.zip -Force'
            }
        }

        stage('Publication dans Nexus (Simulée)') {
            steps {
                bat 'if exist nexus-repo rmdir /S /Q nexus-repo'
                bat 'mkdir nexus-repo'
                bat 'copy Release.zip nexus-repo\\'
                echo "Release publiée dans nexus-repo/Release.zip (Simulation)"
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'Release.zip', fingerprint: true
        }
        success { echo 'BUILD SUCCESS' }
        failure { echo 'BUILD FAILED' }
    }
}