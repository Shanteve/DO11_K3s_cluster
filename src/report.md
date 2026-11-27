## Part 1. Развертывание собственного кластера k3s
### Задание

1. Получить набор виртуальных машин для кластера.
- Я создал Vagrantfile с тремя машинами: 1 master нода и 2 worker ноды.
В production среде нужно обязательно использовать минимум 3 master ноды с Embedded etcd, для отказоустойчивости.
```
Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"
  config.vm.box_check_update = false

  config.vm.define "manager" do |manager|
    manager.vm.hostname = "manager"
    manager.vm.network "private_network", ip: "192.168.56.10"
    manager.vm.provider "virtualbox" do |vb|
      vb.memory = "2048"
      vb.cpus = 4
      vb.name = "manager"
    end
  end

  config.vm.define "worker01" do |worker01|
    worker01.vm.hostname = "worker01"
    worker01.vm.network "private_network", ip: "192.168.56.11"
    worker01.vm.provider "virtualbox" do |vb|
      vb.memory = "2048"
      vb.cpus = 2
      vb.name = "worker01"
    end
  end

  config.vm.define "worker02" do |worker02|
    worker02.vm.hostname = "worker02"
    worker02.vm.network "private_network", ip: "192.168.56.12"
    worker02.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = 2
      vb.name = "worker2"
    end
  end
end
```
- На каждой машине я заранее отключил swap, ведь kubernetes с ним не работает корректно. Пример для master ноды:
![alt text](<images/image copy.png>)

2. Установить k3s на всех трех машинах. При установке не использовать стандартный Ingress Controller при помощи флага `--disable=traefik`.
- Установил master ноду на виртуальную машину manager. Убрав из установки стандартный ingress-controller Traefik
![alt text](<images/image copy 10.png>)
- Для удобства я настроил kubectl на хостовой машине. Для этого я скопировал конфиг /etc/rancher/k3s/k3s.yaml с master ноды на хост машину, затем написал в строчке server адрес моей master ноды и перекинул полученный файл в ~/.kube/config
![alt text](<images/image copy 2.png>)

3. Выполнить подключение узлов к кластеру, используя команду `k3s server` и флаги `--token` и `--server` для рабочих узлов и мастера соответственно. Когда k3s установлен, можно использовать переменную окружения `NODE_TOKEN`.
- Скопировал секретный токен из файла /var/lib/rancher/k3s/server/token и сохранил их в переменный окружения NODE_TOKEN
![alt text](<images/image copy 11.png>)
![alt text](<images/image copy 3.png>)
- Проверка того, что worker'ы успешно подключились к master ноде
![alt text](<images/image copy 4.png>)

4. Установить Ingress Controller Nginx вместо стандартного. Ты можешь использовать официальный файл манифеста Ingress контроллера на базе Nginx, доступный на GitHub.

- Вообще на данный момент лучше не использовать community nginx, т.к. Kubernetes официально объявил о прекращении поддержки Community Ingress NGINX в марте 2026 года. Однако есть официальный контроллер от компании разрабатывающей NIGNX - F5 NGINX Ingress Controller. Я установил именного этого Ingress контроллер через Helm. В РЕАЛЬНОМ ПРОЕКТЕ я бы использовал HAProxy из-за ограничений в бесплатной версии nginx.
Установка и проверка что все компоненты верно запустились
![alt text](images/part_4/image.png)

5. Получить доменное имя и сконфигурировать внутри кластера утилиту `cert-manager`, которая должна генерировать wildcard-сертификат для полученного домена.
- Установил cert-manager с помощью helm
![alt text](images/part_5/image.png)

- Есть небольшая проблема - кластер развёрнут на виртуальных машинах с приватными IP адресами, поэтому мы не можем получить доступ к кластеру из интернета. В реальном проекте можно получить бесплатный доверенный сертификат от Let's Encrypt, но в данном проекте я буду использовать самоподписанный сертификат.
- Вначале я создал ресурс ClusterIssuer. Он определяет, как менеджер сертификатов будет запрашивать сертификаты.
![alt text](<images/part_5/image copy.png>)
- После я создал ресурс Certificate. 
![alt text](image.png)

- Создание данных ресурсов
![alt text](<images/part_5/image copy 2.png>)

6. Создать ресурс Ingress для своего личного домена и настроить его для использования контроллера nginx ingress и полученного сертификата.
- Написал манфест для Ingress
![alt text](images/part_6/image.png)

- Проверка того, что ingress успешно создался
![alt text](<images/part_6/image copy.png>)

7. Создать PV (Persistent Volume) для базы данных PostgreSQL в манифесте из десятого проекта.
- Я добавил в манифест postgersql ресурс PersistentVolume
![alt text](images/part_7/image.png)

8. Запустить приложение, описанное в манифесте.
- Применил манифесты основных приложений
![alt text](images/part_8/image.png)

9. Запустить функциональные тесты Postman и удостовериться в работоспособности приложения.
- ![alt text](images/part_9/image.png)
10. Установить и запустить Prometheus Operator для сбора метрик в системе. Продемонстрировать в отчете результат выполнения команды `kubectl get pods -n monitoring`.
- Установка kube-prometheus-stack через helm
![alt text](images/part_10/image.png)
![alt text](<images/part_10/image copy.png>)

- Вывод результата команды `kubectl get pods -n monitoring`
![alt text](<images/part_10/image copy 3.png>)

- Проверка того, что Grafana точно работает верно
![alt text](<images/part_10/image copy 2.png>)