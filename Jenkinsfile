// Jenkinsfile : pipeline du projet fil rouge
// Construction des images, publication sur Docker Hub, déploiement sur Kubernetes,
// attente des Pods, smoke tests et notification du résultat.
//
// Credentials Jenkins attendus :
//   dockerhub-creds  : identifiant + mot de passe (ou token) Docker Hub
//   kubeconfig-local : fichier kubeconfig du cluster (type Secret file)
//   fil-rouge-env    : fichier .env avec les valeurs sensibles (type Secret file)

// ---------- Notification : console Jenkins + email ----------
def notifier(String resultat) {
    def message = "Job : ${env.JOB_NAME}\nBuild : #${env.BUILD_NUMBER}\nRésultat : ${resultat}\nDétails : ${env.BUILD_URL}"
    echo "=== NOTIFICATION ===\n${message}"
    try {
        mail to: params.NOTIFY_EMAIL,
             subject: "[Jenkins] ${env.JOB_NAME} #${env.BUILD_NUMBER} : ${resultat}",
             body: message
    } catch (err) {
        echo "Email non envoyé (serveur SMTP à configurer dans Jenkins) : ${err.getMessage()}"
    }
}

pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    parameters {
        string(name: 'NOTIFY_EMAIL', defaultValue: 'CHANGEZ_MOI@exemple.com',
               description: 'Adresse qui reçoit la notification du résultat')
    }

    environment {
        // Fournit DOCKERHUB_USR et DOCKERHUB_PSW (valeurs masquées dans les journaux)
        DOCKERHUB        = credentials('dockerhub-creds')
        // Chemins des fichiers secrets fournis par Jenkins
        KUBECONFIG       = credentials('kubeconfig-local')
        ENV_FILE         = credentials('fil-rouge-env')

        IMAGE_BACKEND    = "${DOCKERHUB_USR}/fil-rouge-backend"
        IMAGE_FRONTEND   = "${DOCKERHUB_USR}/fil-rouge-frontend"
        IMAGE_TAG        = "${BUILD_NUMBER}"
        NAMESPACE        = 'fil-rouge'
        // Évite que Git Bash (Windows) transforme les chemins dans les commandes
        MSYS_NO_PATHCONV = '1'
    }

    stages {
        // 1. Récupérer le code depuis GitHub
        stage('Récupération du code') {
            steps {
                checkout scm
            }
        }

        stage('Vérification des outils') {
            steps {
                sh '''
                    git --version
                    docker --version
                    kubectl version --client
                '''
            }
        }

        // 2. Construire les images frontend et backend
        stage('Construction des images') {
            steps {
                sh '''
                    docker build -t fil-rouge-backend:${IMAGE_TAG} backend/
                    docker build -t fil-rouge-frontend:${IMAGE_TAG} frontend/
                '''
            }
        }

        // 3. Taguer avec le numéro de build, puis publier sur Docker Hub
        stage('Tag et publication Docker Hub') {
            steps {
                sh '''
                    docker tag fil-rouge-backend:${IMAGE_TAG} ${IMAGE_BACKEND}:${IMAGE_TAG}
                    docker tag fil-rouge-frontend:${IMAGE_TAG} ${IMAGE_FRONTEND}:${IMAGE_TAG}
                    set +x
                    echo "$DOCKERHUB_PSW" | docker login -u "$DOCKERHUB_USR" --password-stdin
                    set -x
                    docker push ${IMAGE_BACKEND}:${IMAGE_TAG}
                    docker push ${IMAGE_FRONTEND}:${IMAGE_TAG}
                '''
            }
        }

        // 4. Créer ou mettre à jour le Secret Kubernetes depuis le credential Jenkins
        stage('Namespace et Secret Kubernetes') {
            steps {
                sh '''
                    kubectl apply -f k8s/00-namespace.yaml
                    kubectl create secret generic app-secret -n ${NAMESPACE} \
                        --from-env-file="$ENV_FILE" --dry-run=client -o yaml | kubectl apply -f -
                '''
            }
        }

        // 5. Appliquer les manifestes dans un ordre cohérent
        stage('Application des manifestes') {
            steps {
                sh '''
                    kubectl apply -f k8s/01-config.yaml
                    kubectl apply -f k8s/02-db.yaml
                    kubectl apply -f k8s/03-backend.yaml
                    kubectl apply -f k8s/04-frontend.yaml
                '''
            }
        }

        // 6. Mettre à jour les Deployments avec les images du build courant
        stage('Mise à jour des images') {
            steps {
                sh '''
                    kubectl set image deployment/backend backend=${IMAGE_BACKEND}:${IMAGE_TAG} -n ${NAMESPACE}
                    kubectl set image deployment/frontend frontend=${IMAGE_FRONTEND}:${IMAGE_TAG} -n ${NAMESPACE}
                '''
            }
        }

        // 7. Attendre que les Pods soient prêts (échec si le délai est dépassé)
        stage('Attente des déploiements') {
            steps {
                sh '''
                    kubectl rollout status statefulset/db -n ${NAMESPACE} --timeout=180s
                    kubectl rollout status deployment/backend -n ${NAMESPACE} --timeout=180s
                    kubectl rollout status deployment/frontend -n ${NAMESPACE} --timeout=180s
                    kubectl get pods,pvc -n ${NAMESPACE}
                '''
            }
        }

        // 8. Smoke test : un Pod temporaire interroge le backend et le frontend
        stage('Smoke test') {
            steps {
                sh '''
                    kubectl run smoke-${BUILD_NUMBER} -n ${NAMESPACE} --rm -i --restart=Never \
                        --image=busybox:1.36 --command -- sh -c \
                        "wget -q -O- http://backend:5000/api/health | grep -q ok && wget -q -O /dev/null http://frontend/ && wget -q -O- http://frontend/api/health | grep -q ok"
                '''
            }
        }
    }

    // 9. Notifier le résultat (console et email)
    post {
        success {
            script { notifier('SUCCÈS') }
        }
        failure {
            script { notifier('ÉCHEC') }
        }
        always {
            sh 'docker logout || true'
        }
    }
}
