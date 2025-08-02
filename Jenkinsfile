pipeline {
    agent { label 'docker-agent-node' }
    stages {
        stage('Add Helm Repos') {
            steps {
                sh 'helm repo add prometheus-community https://prometheus-community.github.io/helm-charts || true'
                sh 'helm repo add grafana https://grafana.github.io/helm-charts || true'
                sh 'helm repo update'
            }
        }
        stage('Deploy Prometheus') {
            steps {
                sh 'helm upgrade --install prometheus prometheus-community/prometheus -n monitoring --create-namespace -f prometheus/values.yaml'
            }
        }
        stage('Deploy Grafana') {
            steps {
                sh 'helm upgrade --install grafana grafana/grafana -n monitoring --create-namespace -f grafana/values.yaml'
            }
        }
    }
}
