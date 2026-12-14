pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Build Maven') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw -B clean package -DskipTests'
                }
            }
        }

        stage('SonarQube') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh './mvnw -B org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=gestionprojets -Dsonar.projectName=gestionprojets'
                    }
                }
            }
        }

        stage('Build images') {
            steps { sh 'docker compose build' }
        }

        stage('Deploy') {
            steps {
                sh 'docker compose down || true'
                sh 'docker compose up -d'
            }
        }

        stage('Verify') {
            steps {
                sh 'docker compose ps'
                sh 'sleep 40'
                sh 'curl -s -o /dev/null -w "Backend HTTP %{http_code}\\n" http://localhost:8081/ || true'
            }
        }
    }

    post {
        success {
            echo 'Pipeline termine avec succes'
            mail to: 'benamarahiba41@gmail.com',
                 subject: "SUCCES : ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Le build a réussi.\nDétails : ${env.BUILD_URL}"
        }
        failure {
            echo 'Pipeline en echec : consulter la Console Output'
            mail to: 'benamarahiba41@gmail.com',
                 subject: "ECHEC : ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Le build a échoué.\nLogs : ${env.BUILD_URL}console"
        }
    }
}
