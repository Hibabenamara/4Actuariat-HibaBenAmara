pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 40, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    environment {
        DOCKERHUB_USER = 'hibabenamara'
        BACKEND_IMAGE = 'hibabenamara/hibabenamara-4actuariat-gestionprojets'
        FRONTEND_IMAGE = 'hibabenamara/hibabenamara-4actuariat-gestionprojets-front'
        LOCAL_BACKEND_IMAGE = 'hibabenamara-4actuariat-gestionprojets:latest'
        LOCAL_FRONTEND_IMAGE = 'hibabenamara-4actuariat-gestionprojets-front:latest'
        K8S_NAMESPACE = 'devops'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.IMAGE_TAG = "1.0.${env.BUILD_NUMBER}"
                    echo "Version a construire : ${env.IMAGE_TAG}"
                }
            }
        }

        stage('Build Maven') {
            steps {
                sh '''
                    docker rm -f mysql-test 2>/dev/null || true
                    docker run -d --name mysql-test \
                        -e MYSQL_ROOT_PASSWORD=root \
                        -e MYSQL_DATABASE=test_db \
                        -p 3307:3306 mysql:8.0

                    for i in $(seq 1 30); do
                        if docker exec mysql-test mysqladmin ping -h127.0.0.1 -uroot -proot --silent; then
                            exit 0
                        fi
                        sleep 5
                    done
                    echo "MySQL de test non disponible"
                    exit 1
                '''
                dir('backend') {
                    withEnv(['SPRING_DATASOURCE_URL=jdbc:mysql://127.0.0.1:3307/test_db?allowPublicKeyRetrieval=true&useSSL=false',
                             'SPRING_DATASOURCE_USERNAME=root',
                             'SPRING_DATASOURCE_PASSWORD=root']) {
                        sh '''
                            chmod +x mvnw
                            ./mvnw -B clean package
                        '''
                    }
                }
            }
            post {
                always {
                    sh 'docker rm -f mysql-test || true'
                }
            }
        }

        stage('SonarQube') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh '''
                            ./mvnw -B \
                              org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                              -Dsonar.projectKey=gestionprojets \
                              -Dsonar.projectName=gestionprojets
                        '''
                    }
                }
            }
        }

        stage('Build images') {
            steps {
                sh '''
                    docker compose build backend frontend
                    docker tag ${LOCAL_BACKEND_IMAGE} ${BACKEND_IMAGE}:${IMAGE_TAG}
                    docker tag ${LOCAL_FRONTEND_IMAGE} ${FRONTEND_IMAGE}:${IMAGE_TAG}
                '''
            }
        }

        stage('Push Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                        set +x
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin

                        docker push ${BACKEND_IMAGE}:${IMAGE_TAG}
                        docker push ${FRONTEND_IMAGE}:${IMAGE_TAG}

                        docker tag ${BACKEND_IMAGE}:${IMAGE_TAG} ${BACKEND_IMAGE}:latest
                        docker tag ${FRONTEND_IMAGE}:${IMAGE_TAG} ${FRONTEND_IMAGE}:latest

                        docker push ${BACKEND_IMAGE}:latest
                        docker push ${FRONTEND_IMAGE}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy Kubernetes') {
            steps {
                sh '''
                    kubectl create namespace ${K8S_NAMESPACE} \
                        --dry-run=client -o yaml | kubectl apply -f -

                    kubectl apply -f k8s/mysql-deployment.yaml
                    kubectl rollout status deployment/mysql \
                        -n ${K8S_NAMESPACE} --timeout=300s

                    sed -e "s#DOCKERHUB_USER#${DOCKERHUB_USER}#g" \
                        -e "s#${BACKEND_IMAGE}:latest#${BACKEND_IMAGE}:${IMAGE_TAG}#g" \
                        k8s/spring-deployment.yaml | kubectl apply -f -

                    sed -e "s#DOCKERHUB_USER#${DOCKERHUB_USER}#g" \
                        -e "s#${FRONTEND_IMAGE}:latest#${FRONTEND_IMAGE}:${IMAGE_TAG}#g" \
                        k8s/frontend-deployment.yaml | kubectl apply -f -

                    kubectl rollout status deployment/spring \
                        -n ${K8S_NAMESPACE} --timeout=600s
                    kubectl rollout status deployment/frontend \
                        -n ${K8S_NAMESPACE} --timeout=600s
                '''
            }
        }

        stage('Verify') {
            steps {
                sh '''
                    echo "===== PODS, SERVICES, DEPLOYMENTS ====="
                    kubectl get pods,svc,deployments -n ${K8S_NAMESPACE} -o wide

                    echo "===== ENDPOINTS ====="
                    kubectl get endpoints -n ${K8S_NAMESPACE}

                    NODE_IP=$(kubectl get nodes \
                      -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
                    echo "IP du noeud : $NODE_IP"

                    for i in $(seq 1 12); do
                        if curl -fsS "http://${NODE_IP}:30081/actuator/health"; then
                            echo "Backend UP"
                            break
                        fi
                        if [ "$i" -eq 12 ]; then
                            echo "Backend non disponible"
                            exit 1
                        fi
                        echo "Attente du backend ($i/12)..."
                        sleep 10
                    done

                    echo "===== API -> BASE DE DONNEES ====="
                    curl -fsS "http://${NODE_IP}:30081/entreprise/all"

                    echo "===== FRONTEND ====="
                    curl -fsS -o /dev/null "http://${NODE_IP}:30080"
                    echo "Frontend accessible : http://${NODE_IP}:30080"
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline termine avec succes'
            mail to: 'benamarahiba41@gmail.com',
                 subject: "SUCCES : ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Le pipeline CI/CD a reussi.\nVersion : ${env.IMAGE_TAG}\nDetails : ${env.BUILD_URL}"
        }
        failure {
            echo 'Pipeline en echec : consulter la Console Output'
            mail to: 'benamarahiba41@gmail.com',
                 subject: "ECHEC : ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Le pipeline CI/CD a echoue.\nLogs : ${env.BUILD_URL}console"
        }
    }
}
