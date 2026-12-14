# DO11_AdvK8s — развёртывание многоузлового Kubernetes-кластера

Учебный DevOps-проект Школы 21, посвящённый развёртыванию и администрированию Kubernetes-кластера на базе K3s. В рамках проекта микросервисное приложение из [DO10_Kubernetes](https://github.com/Shanteve/DO10_Kubernetes) перенесено из Minikube в кластер на трёх виртуальных машинах.

> [Задание School 21](README_RUS.md) · [Подробный отчёт с командами и скриншотами](src/report.md)

## Используемые технологии

Kubernetes (K3s), Helm, Vagrant, VirtualBox, Ubuntu 24.04, F5 NGINX Ingress Controller, cert-manager, PostgreSQL, RabbitMQ, Prometheus, Grafana, Postman.

## Что реализовано

- Подготовка трёх виртуальных машин с помощью Vagrant и VirtualBox: одна control-plane и две worker-ноды.
- Развёртывание K3s без встроенного Traefik и настройка удалённого управления через kubectl.
- Установка F5 NGINX Ingress Controller через Helm и маршрутизация HTTP/HTTPS-трафика через Ingress.
- Настройка cert-manager, ресурсов ClusterIssuer и Certificate для выпуска самоподписанного TLS-сертификата.
- Развёртывание семи микросервисов, PostgreSQL и RabbitMQ с использованием Kubernetes-манифестов.
- Настройка постоянного хранилища PostgreSQL с помощью PV и PVC.
- Развёртывание стека мониторинга kube-prometheus-stack (Prometheus Operator, Prometheus, Grafana).
- Функциональное тестирование API с помощью Postman.

## Структура проекта

```text
src/
├── Vagrantfile                         # Конфигурация виртуальных машин
├── manifests/                          # Манифесты приложения
├── new_manifests/                      # Ingress и TLS-сертификаты
├── services/                           # Исходный код микросервисов
├── images/                             # Скриншоты выполнения
├── application_tests.postman_collection.json
└── report.md                           # Отчёт о выполнении проекта
```

## Архитектура

```mermaid
flowchart TD
    Client[Client / Postman] -->|HTTPS| Ingress[F5 NGINX Ingress Controller]
    CM[cert-manager] -. TLS .-> Ingress
    subgraph Cluster[K3s cluster]
        Manager[manager — control-plane]
        W1[worker01]
        W2[worker02]
        Manager --- W1
        Manager --- W2
        subgraph App[Application workloads]
            Gateway[gateway-service]
            Session[session-service]
            Hotel[hotel-service]
            Booking[booking-service]
            Payment[payment-service]
            Loyalty[loyalty-service]
            Report[report-service]
            Gateway --> Session & Hotel & Booking & Payment & Loyalty & Report
            DB[(PostgreSQL)]
            MQ[RabbitMQ]
            PV[(Local PV / PVC)]
            DB --- PV
        end
        subgraph Monitoring[Monitoring]
            Prometheus --> Grafana
        end
    end
    Ingress -->|/api/v1/gateway| Gateway
    Ingress -->|/api/v1/auth| Session
    PV -. local storage .-> W1
    Prometheus -. cluster metrics .-> W1 & W2 & Manager
```

Схема логическая: микросервисы используют PostgreSQL и RabbitMQ, а их размещение по нодам определяется Kubernetes. PostgreSQL использует локальное хранилище на `worker01`. Ingress и cert-manager работают внутри кластера.

| Нода | IP-адрес | vCPU | RAM |
| --- | --- | ---: | ---: |
| manager (control-plane) | 192.168.56.10 | 2 | 2 ГБ |
| worker01 | 192.168.56.11 | 2 | 2 ГБ |
| worker02 | 192.168.56.12 | 1 | 1 ГБ |

## Запуск проекта

### 1. Подготовка окружения

Необходимы VirtualBox, Vagrant, kubectl, Helm и доступ к интернету для загрузки образов. Виртуальные машины требуют суммарно 5 ГБ RAM без учёта хостовой системы; для полного стека с мониторингом может потребоваться увеличить ресурсы.

```bash
git clone https://github.com/Shanteve/DO11_AdvK8s.git
cd DO11_AdvK8s/src
vagrant up
```

На каждой виртуальной машине отключить swap (`sudo swapoff -a`).

### 2. Развёртывание K3s

На `manager`:

```bash
vagrant ssh manager
curl -sfL https://get.k3s.io | sh -s - server \
  --disable=traefik --node-ip=192.168.56.10 \
  --flannel-iface=eth1 --tls-san=192.168.56.10
sudo cat /var/lib/rancher/k3s/server/node-token
exit
```

На каждой worker-ноде (`vagrant ssh worker01` и `vagrant ssh worker02`) выполнить, подставив её IP и токен менеджера:

```bash
curl -sfL https://get.k3s.io | K3S_URL=https://192.168.56.10:6443 \
  K3S_TOKEN='<NODE_TOKEN>' sh -s - agent \
  --node-ip='<WORKER_IP>' --flannel-iface=eth1
```

Скопировать kubeconfig на хост, не перезаписывая существующую конфигурацию kubectl:

```bash
mkdir -p ~/.kube
vagrant ssh manager -c 'sudo cat /etc/rancher/k3s/k3s.yaml' > ~/.kube/do11-config
chmod 600 ~/.kube/do11-config
# В ~/.kube/do11-config заменить 127.0.0.1 на 192.168.56.10
export KUBECONFIG="$HOME/.kube/do11-config"
kubectl get nodes -o wide
```

Имя приватного интерфейса при необходимости проверить командой `ip -br addr`.

### 3. Установка Ingress Controller и cert-manager

```bash
helm install nginx-ingress oci://ghcr.io/nginx/charts/nginx-ingress \
  -n nginx-ingress --create-namespace

helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  -n cert-manager --create-namespace --set crds.enabled=true --wait
```

### 4. Развёртывание приложения

Подготовить каталог локального PV на `worker01`:

```bash
vagrant ssh worker01 -c 'sudo mkdir -p /var/lib/rancher/k3s/storage/my_postgresql'
```

Проверить настройки `manifests/00-configmap.yaml` и `manifests/01-secret.yaml`, заменить пароли и ключи перед использованием вне учебного стенда.

```bash
kubectl apply -f manifests/
kubectl apply -f new_manifests/00-selfsigned-issuer.yml
kubectl apply -f new_manifests/01-selfsigned-certificate.yml
kubectl apply -f new_manifests/02-ingress.yml
kubectl get pods,svc,ingress,pv,pvc,certificate
```

Манифесты используют готовые образы `shanteve/*:1.0`. Если образы недоступны, их необходимо собрать из `services/`, опубликовать в доступном registry и обновить ссылки в манифестах.

### 5. Мониторинг и проверка

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace
kubectl get pods -n monitoring
kubectl -n monitoring port-forward svc/kube-prometheus-stack-grafana 3000:80
```

Grafana доступна по адресу `http://localhost:3000` после запуска port-forward.

Для проверки API узнать адрес Ingress (`kubectl get svc -n nginx-ingress`), сопоставить его с `shanteve.com` в локальном `/etc/hosts` и импортировать `application_tests.postman_collection.json` в Postman. Использовать HTTPS и пути `/api/v1/gateway` и `/api/v1/auth`. Сертификат самоподписанный: его необходимо добавить в доверенные либо отключить проверку сертификатов только для учебного тестирования.

Подробности и скриншоты каждого этапа приведены в [отчёте](src/report.md). Команды выше — инструкция для ручного воспроизведения стенда, а не автоматический provisioner.

## Результат

Развёрнут учебный многоузловой Kubernetes-кластер с микросервисным приложением, HTTPS-доступом, постоянным хранилищем и мониторингом. Кластер использует одну control-plane-ноду и не обеспечивает отказоустойчивость управляющего слоя.
