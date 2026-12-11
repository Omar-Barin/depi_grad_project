pipeline {
    agent any

    environment {
        DOCKERHUB_CREDS = credentials('dockerhub-creds')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Lint & Syntax Check') {
            steps {
                sh '''
                    docker run --rm -v "$PWD":/app -w /app python:3.11-slim \
                        python -m py_compile server/main.py server/dbconfig.py server/models/db_models.py server/models/models.py alert-service/main.py

                    docker run --rm -v "$PWD/client":/app -w /app node:20-alpine \
                        sh -c "npm ci && npm run lint"
                '''
            }
        }

        stage('Build & Push Docker Images') {
            steps {
                sh '''
                    echo "$DOCKERHUB_CREDS_PSW" | docker login -u "$DOCKERHUB_CREDS_USR" --password-stdin

                    docker build -t "$DOCKERHUB_CREDS_USR/inventory-server:${BUILD_NUMBER}" -t "$DOCKERHUB_CREDS_USR/inventory-server:latest" ./server
                    docker build -t "$DOCKERHUB_CREDS_USR/inventory-alert:${BUILD_NUMBER}" -t "$DOCKERHUB_CREDS_USR/inventory-alert:latest" ./alert-service
                    docker build -t "$DOCKERHUB_CREDS_USR/inventory-client:${BUILD_NUMBER}" -t "$DOCKERHUB_CREDS_USR/inventory-client:latest" ./client

                    docker push "$DOCKERHUB_CREDS_USR/inventory-server:${BUILD_NUMBER}"
                    docker push "$DOCKERHUB_CREDS_USR/inventory-server:latest"
                    docker push "$DOCKERHUB_CREDS_USR/inventory-alert:${BUILD_NUMBER}"
                    docker push "$DOCKERHUB_CREDS_USR/inventory-alert:latest"
                    docker push "$DOCKERHUB_CREDS_USR/inventory-client:${BUILD_NUMBER}"
                    docker push "$DOCKERHUB_CREDS_USR/inventory-client:latest"
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([file(credentialsId: 'inventory-env', variable: 'ENV_FILE')]) {
                    sh '''
                        tr -d '\\r' < "$ENV_FILE" > .env.tmp
                        set -a
                        . ./.env.tmp
                        set +a
                        rm -f .env.tmp
                        export DOCKERHUB_USER="$DOCKERHUB_CREDS_USR"
                        ENVSUBST_VARS='${DOCKERHUB_USER} ${POSTGRES_USER} ${POSTGRES_PASSWORD} ${POSTGRES_DB} ${DB_HOST} ${DB_PORT} ${BACKEND_URL} ${CHECK_INTERVAL} ${LOW_STOCK_THRESHOLD} ${GRAFANA_ADMIN_USER} ${GRAFANA_ADMIN_PASSWORD}'

                        kubectl delete deployment node-exporter --ignore-not-found=true
                        for f in k8s/*.yaml; do printf '\\n---\\n'; envsubst "$ENVSUBST_VARS" < "$f"; done | kubectl apply -f -

                        kubectl rollout status deployment/postgres --timeout=120s
                        kubectl rollout restart deployment/server deployment/alert-service deployment/client deployment/prometheus deployment/grafana
                        kubectl rollout status deployment/server --timeout=120s
                        kubectl rollout status deployment/alert-service --timeout=120s
                        kubectl rollout status deployment/client --timeout=120s
                        kubectl rollout status deployment/prometheus --timeout=120s
                        kubectl rollout status deployment/grafana --timeout=120s
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    echo "Waiting 30 seconds for pods and Ingress routes to settle..."
                    sleep 30

                    echo "Checking frontend dashboard..."
                    curl -fsS http://localhost/ > /dev/null

                    echo "Checking backend health and database connection..."
                    curl -fsS http://localhost/api/health
                    echo ""
                    curl -fsS http://localhost/api/products > /dev/null

                    echo "Checking alert service health..."
                    curl -fsS http://localhost/alerts/health
                    echo ""

                    echo "All deployed endpoints passed smoke tests!"
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
        success {
            echo "Deployment #${BUILD_NUMBER} completed successfully."
        }
        failure {
            echo "Pipeline failed on build #${BUILD_NUMBER}."
        }
    }
}
