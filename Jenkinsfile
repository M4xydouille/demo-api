pipeline {
    agent any

    options {
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '15'))
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
        timestamps()
    }

    environment {
        REGISTRY   = 'localhost:5000'   // registre prive (Docker Hub pas encore dispo)
        IMAGE_NAME = 'localhost:5000/demo-api'
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    // on reprend la config SCM du job multibranch
                    def scmVars = checkout scm
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${scmVars.GIT_COMMIT.take(7)}"
                }
                echo "Image qui va etre construite : ${IMAGE_NAME}:${IMAGE_TAG}"
            }
        }

        stage('Install') {
            agent { docker { image 'node:22-alpine'; reuseNode true } }
            steps {
                sh 'npm ci'
            }
        }

        // bonus : lint et tests en parallele
        stage('Lint & Tests') {
            parallel {
                stage('Lint') {
                    agent { docker { image 'node:22-alpine'; reuseNode true } }
                    steps {
                        sh 'npm run lint'
                    }
                }
                stage('Tests') {
                    agent { docker { image 'node:22-alpine'; reuseNode true } }
                    steps {
                        sh 'npm test'
                    }
                    post {
                        always {
                            // publie le rapport meme si un test plante
                            junit testResults: 'reports/junit.xml', allowEmptyResults: false
                        }
                    }
                }
            }
        }

        stage('Build image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
            }
        }

        stage('Scan sécurité') {
            steps {
                // exit-code 1 => le pipeline casse si une CVE CRITICAL est trouvee
                sh '''
                    docker run --rm \
                      -v /var/run/docker.sock:/var/run/docker.sock \
                      -v trivy-cache:/root/.cache \
                      aquasec/trivy:latest image \
                      --scanners vuln --severity CRITICAL --exit-code 1 --no-progress \
                      $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Push') {
            when { branch 'main' }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin $REGISTRY'
                }
                sh '''
                    docker push $IMAGE_NAME:$IMAGE_TAG
                    docker tag $IMAGE_NAME:$IMAGE_TAG $IMAGE_NAME:latest
                    docker push $IMAGE_NAME:latest
                '''
            }
        }

        stage('Déploiement recette') {
            when { branch 'main' }
            steps {
                sh '''
                    docker rm -f demo-api-recette || true
                    docker run -d --name demo-api-recette \
                      -p 3001:3000 \
                      -e APP_VERSION=$IMAGE_TAG \
                      --restart unless-stopped \
                      $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Smoke test') {
            when { branch 'main' }
            steps {
                sh '''
                    for i in 1 2 3 4 5; do
                      if docker exec demo-api-recette wget -qO- http://localhost:3000/health; then
                        echo ""
                        echo "Smoke test OK (essai $i)"
                        exit 0
                      fi
                      echo "essai $i rate, on attend 5s"
                      sleep 5
                    done
                    echo "Smoke test KO apres 5 essais"
                    exit 1
                '''
            }
        }

        stage('Validation production') {
            when { branch 'main' }
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    input message: "Deployer ${IMAGE_NAME}:${IMAGE_TAG} en production ?", ok: 'Valider'
                }
                echo "Deploiement en production simule de ${IMAGE_NAME}:${IMAGE_TAG}"
            }
        }
    }

    post {
        always {
            sh 'docker logout $REGISTRY || true'
            cleanWs()
        }
        success {
            echo "SUCCES : pipeline ${env.JOB_NAME} #${env.BUILD_NUMBER} OK (image ${IMAGE_NAME}:${env.IMAGE_TAG})"
        }
        failure {
            echo "ECHEC : pipeline ${env.JOB_NAME} #${env.BUILD_NUMBER} en erreur, voir ${env.BUILD_URL}console"
        }
    }
}
