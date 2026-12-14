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

        stage('Deploy Kubernetes') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                        kubectl create namespace devops --dry-run=client -o yaml | kubectl apply -f -
                        kubectl apply -f k8s/mysql-deployment.yaml
                        sed "s#DOCKERHUB_USER#$DH_USER#g" k8s/spring-deployment.yaml | kubectl apply -f -
                        sed "s#DOCKERHUB_USER#$DH_USER#g" k8s/frontend-deployment.yaml | kubectl apply -f -
                        kubectl -n devops rollout restart deployment/spring deployment/frontend
                        kubectl -n devops rollout status deployment/spring --timeout=600s
                        kubectl -n devops get pods,svc
                    '''
                }
            }
        }

         stage('Verify') {
            steps {
                sh 'kubectl get pods -n devops'
                sh 'kubectl rollout status deployment/mysql -n devops --timeout=180s'
                sh 'kubectl rollout status deployment/spring -n devops --timeout=180s'
                sh 'kubectl rollout status deployment/frontend -n devops --timeout=180s'
                sh '''
                    NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
                    echo "IP du noeud : $NODE_IP"
                    for i in $(seq 1 12); do
                        if curl -fs http://$NODE_IP:30081/actuator/health > /dev/null; then
                            echo "Backend UP"
                            exit 0
                        fi
                        echo "Attente du backend ($i/12)..."
                        sleep 10
                    done
                    echo "Backend non disponible"
                    exit 1
                '''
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
