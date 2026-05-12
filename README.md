# Kubernetes Observability Lab — GKE + Prometheus + Grafana

Projeto prático de observabilidade em Kubernetes utilizando Google Kubernetes Engine (GKE), Prometheus Operator, Grafana, ServiceMonitor, PodMonitor e monitoramento de aplicações NGINX com métricas expostas via nginx-prometheus-exporter.

---

# 🚀 Objetivo do Projeto

Este laboratório foi desenvolvido com foco em:

* Observabilidade em ambientes Kubernetes
* Monitoramento de workloads e pods
* Coleta de métricas com Prometheus
* Visualização de métricas no Grafana
* Configuração de ServiceMonitor e PodMonitor
* Criação de regras com PrometheusRule
* Deploy de aplicações em cluster GKE
* Troubleshooting e monitoramento cloud-native

O projeto foi criado como prática de estudos em Kubernetes, monitoramento e infraestrutura moderna.

---

# 🏗️ Arquitetura do Projeto

```text
NGINX Application
       ↓
nginx-prometheus-exporter
       ↓
PodMonitor / ServiceMonitor
       ↓
Prometheus Operator
       ↓
Prometheus
       ↓
Grafana Dashboards
```

---

# ☁️ Ambiente Utilizado

## Infraestrutura

* Google Kubernetes Engine (GKE)
* Kubernetes
* Docker
* Linux

## Observabilidade

* Prometheus
* Prometheus Operator
* Grafana
* ServiceMonitor
* PodMonitor
* PrometheusRule

## Aplicação Monitorada

* NGINX
* nginx-prometheus-exporter

---

# 📂 Estrutura do Projeto

```text
.
├── nginx-configmap.yaml
├── nginx-deployment.yaml
├── nginx-service.yaml
├── nginx-servicemonitor.yaml
├── nginx-prometheusrules.yaml
├── nginx-pod.yaml
└── nginx-podmonitor.yaml
```

---

# 📄 Explicação dos Arquivos

---

## nginx-pod.yaml

Arquivo responsável pela criação de um Pod Kubernetes contendo:

* aplicação NGINX
* exporter de métricas Prometheus

### Componentes do Pod

### Container 1 — NGINX

Responsável por servir a aplicação web.

### Container 2 — nginx-prometheus-exporter

Responsável por expor métricas do NGINX no endpoint `/metrics`.

Essas métricas são coletadas posteriormente pelo Prometheus.

### Recursos utilizados

* Multi-container Pod
* VolumeMounts
* ConfigMap
* Exposição de portas
* Métricas Prometheus
* Sidecar pattern

### Portas expostas

| Porta | Função              |
| ----- | ------------------- |
| 80    | Aplicação NGINX     |
| 9113  | Métricas Prometheus |

---

## nginx-podmonitor.yaml

Arquivo responsável pela criação de um `PodMonitor` utilizado pelo Prometheus Operator.

### O que o PodMonitor faz?

O PodMonitor permite que o Prometheus descubra e monitore métricas diretamente dos Pods Kubernetes.

### Configurações importantes

* namespaceSelector
* selector por labels
* intervalo de scraping
* endpoint `/metrics`
* porta `9113`

### Conceitos utilizados

* Prometheus Operator
* Scraping
* Observabilidade
* Monitoramento de Pods
* Kubernetes Monitoring

---

## nginx-deployment.yaml

Responsável pelo deployment da aplicação NGINX no cluster Kubernetes.

### Principais responsabilidades

* gerenciamento de replicas
* criação automática de pods
* rolling updates
* gerenciamento declarativo

### Conceitos utilizados

* Deployments
* ReplicaSets
* Labels
* Selectors
* Rolling Updates

---

## nginx-service.yaml

Arquivo responsável pela exposição da aplicação NGINX dentro do cluster Kubernetes.

### Principais responsabilidades

* comunicação entre workloads
* exposição de portas
* integração com monitoramento

### Conceitos utilizados

* ClusterIP
* Networking Kubernetes
* Service Discovery

---

## nginx-servicemonitor.yaml

Arquivo responsável pela integração entre Prometheus Operator e Services Kubernetes.

### O que o ServiceMonitor faz?

Permite que o Prometheus descubra automaticamente serviços monitorados.

### Principais responsabilidades

* descoberta automática
* scraping de métricas
* monitoramento contínuo

### Conceitos utilizados

* ServiceMonitor
* Endpoints
* Scraping
* Observabilidade

---

## nginx-prometheusrules.yaml

Arquivo responsável pela criação de regras customizadas no Prometheus.

### Principais responsabilidades

* alertas
* thresholds
* regras de monitoramento
* troubleshooting

### Conceitos utilizados

* PrometheusRule
* Alerting Rules
* Métricas
* Monitoramento

---

## nginx-configmap.yaml

Arquivo responsável por externalizar configurações da aplicação NGINX.

### Principais responsabilidades

* gerenciamento de configurações
* desacoplamento entre configuração e imagem
* parametrização da aplicação

### Conceitos utilizados

* ConfigMap
* Kubernetes Native Configuration

---

# 📊 Observabilidade com Prometheus e Grafana

O ambiente foi configurado para:

* monitorar workloads Kubernetes
* coletar métricas da aplicação NGINX
* expor métricas via nginx-prometheus-exporter
* visualizar métricas no Grafana
* validar disponibilidade da aplicação
* praticar troubleshooting e observabilidade

---

# 🔍 Conceitos Praticados

Durante este laboratório foram praticados:

✅ Kubernetes Deployments

✅ Kubernetes Pods

✅ Multi-container Pods

✅ ConfigMaps

✅ Services

✅ ServiceMonitor

✅ PodMonitor

✅ Prometheus Operator

✅ PrometheusRule

✅ Grafana Dashboards

✅ Observabilidade

✅ Troubleshooting

✅ Métricas de aplicações

✅ Monitoramento de containers

✅ Workloads Kubernetes

✅ Sidecar Pattern

---

# 🧠 Aprendizados

Este projeto foi importante para consolidar conhecimentos relacionados a:

* arquitetura Kubernetes
* observabilidade moderna
* monitoramento cloud-native
* troubleshooting
* integração Prometheus + Grafana
* monitoramento de aplicações containerizadas
* coleta de métricas em workloads Kubernetes

Além disso, permitiu experiência prática com componentes amplamente utilizados em ambientes reais de produção.

---

# 🛠️ Possíveis Evoluções

Próximos passos planejados:

* integração com Alertmanager
* dashboards customizados no Grafana
* métricas customizadas
* monitoramento de múltiplos workloads
* Helm Charts
* GitHub Actions CI/CD
* integração com Loki
* centralização de logs

---

# 📌 Tecnologias

* Kubernetes
* GKE
* Docker
* Prometheus
* Grafana
* YAML
* Linux
* Git
* NGINX

---

# 👨‍💻 Autor

Henrique Queiroz Reuter

* LinkedIn: https://linkedin.com/in/henriquereuter
* GitHub: https://github.com/hqr999

