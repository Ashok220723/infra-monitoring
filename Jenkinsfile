pipeline {
    agent any

    environment {
        KUBE_CRED = 'kubeconfig-dev-kt-k8s'
    }

    stages {
        stage('Deploy Monitoring Stack') {
            steps {
                withKubeConfig(credentialsId: "${KUBE_CRED}") {
                    
                    // Create monitoring namespace
                    sh "kubectl apply -f k8s/namespace.yaml --validate=false"

                    // Deploy Prometheus (Helm way)
                    sh '''
                        helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
                        helm repo update
                        helm upgrade --install prometheus prometheus-community/kube-prometheus-stack \
                            --namespace monitoring --create-namespace \
                            --set grafana.adminPassword=admin123 \
                            --set grafana.service.type=LoadBalancer \
                            -f k8s/values-docker-desktop.yaml
                    '''

                    // Verify deployments
                    sh "kubectl get pods -n monitoring"
                }
            }
        }
    }

    post {
        success {
            echo "✅ Prometheus & Grafana deployed successfully!"
        }
        failure {
            echo "❌ Deployment failed, check logs!"
        }
    }
}
