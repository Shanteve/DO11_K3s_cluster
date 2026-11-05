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
- Я установил master ноду на виртуальную машину manager. Убрав из установки стандартный ingress-controller Traefik
![alt text](images/image.png)
- Для удобства я настроил kubectl на хостовой машине. Для этого я скопировал конфиг /etc/rancher/k3s/k3s.yaml с master ноды на хост машину, затем написал в строчке server адрес моей master ноды и перекинул полученный файл в ~/.kube/config
![alt text](<images/image copy 2.png>)

3. Выполнить подключение узлов к кластеру, используя команду `k3s server` и флаги `--token` и `--server` для рабочих узлов и мастера соответственно. Когда k3s установлен, можно использовать переменную окружения `NODE_TOKEN`.
- Я скопировал секретный токен из файла /var/lib/rancher/k3s/server/token и сохранил их в переменный окружения NODE_TOKEN
![alt text](<images/image copy 3.png>)
![alt text](<images/image copy 4.png>)
- Проверка того, что worker'ы успешно подключились к master ноде
![alt text](<images/image copy 5.png>)

4. Установить Ingress Controller Nginx вместо стандартного. Ты можешь использовать официальный файл манифеста Ingress контроллера на базе Nginx, доступный на GitHub.

- Желательно устанавливать Ingress контроллер Nginx'а через Helm, но в данном задании я загрузил его напрямую через yaml файлы с гитхаба. (Вообще на данный момент не желательно использовать nginx, т.к. Kubernetes официально объявил о прекращении поддержки Community Ingress NGINX в марте 2026 года. Но для учебного проекта ещё можно)
![alt text](<images/image copy 6.png>)
- Проверка того, что всё верно установилось
![alt text](<images/image copy 7.png>)

5. Получить доменное имя и сконфигурировать внутри кластера утилиту `cert-manager`, которая должна генерировать wildcard-сертификат для полученного домена.

6. Создать ресурс Ingress для своего личного домена и настроить его для использования контроллера nginx ingress и полученного сертификата.

7. Создать PV (Persistent Volume) для базы данных PostgreSQL в манифесте из десятого проекта.

8. Запустить приложение, описанное в манифесте.

9. Запустить функциональные тесты Postman и удостовериться в работоспособности приложения.

10. Установить и запустить Prometheus Operator для сбора метрик в системе. Продемонстрировать в отчете результат выполнения команды `kubectl get pods -n monitoring`.