
pipeline {
    agent any

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Récupération du projet') {
            steps {
                checkout scm
            }
        }

        stage('Tests unitaires') {
            steps {
                dir('backend/backend') {
                    sh 'mvn test'
                }
            }
            post {
                always {
                    dir('backend/backend') {
                        junit allowEmptyResults: true,
                              testResults: 'target/surefire-reports/*.xml'
                    }
                }
            }
        }

        stage('Analyse SonarQube') {
            steps {
                dir('backend/backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh 'mvn sonar:sonar'
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Création du livrable') {
            steps {
                dir('backend/backend') {
                    sh 'mvn package -DskipTests'
                    sh 'ls -l target/*.jar'
                }
            }
            post {
                success {
                    archiveArtifacts artifacts: 'backend/backend/target/*.jar',
                                     fingerprint: true
                }
            }
        }
    }


pipeline {
    agent any

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Récupération du projet') {
            steps {
                checkout scm
            }
        }

        stage('Tests unitaires') {
            steps {
                dir('backend/backend') {
                    sh 'mvn test'
                }
            }
            post {
                always {
                    dir('backend/backend') {
                        junit allowEmptyResults: true,
                              testResults: 'target/surefire-reports/*.xml'
                    }
                }
            }
        }

        stage('Analyse SonarQube') {
            steps {
                dir('backend/backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh 'mvn sonar:sonar'
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Création du livrable') {
            steps {
                dir('backend/backend') {
                    sh 'mvn package -DskipTests'
                    sh 'ls -l target/*.jar'
                }
            }
            post {
                success {
                    archiveArtifacts artifacts: 'backend/backend/target/*.jar',
                                     fingerprint: true
                }
            }
        }
    }

    post {
        failure {
            mail to: 'chaymaayari444@gmail.com',
                 subject: "ECHEC du build : ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: """Job : ${env.JOB_NAME}
Build : ${env.BUILD_NUMBER}
Console : ${env.BUILD_URL}console"""
        }
    }
}
