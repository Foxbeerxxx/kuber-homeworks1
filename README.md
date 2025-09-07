# Домашнее задание к занятию "`Kubernetes. Причины появления. Команда kubectl`" - `Татаринцев Алексей`

---

### Задание 1


```
Инструкция к заданию
Установка MicroK8S:

sudo apt update,
sudo apt install snapd,
sudo snap install microk8s --classic,
добавить локального пользователя в группу sudo usermod -a -G microk8s $USER,
изменить права на папку с конфигурацией sudo chown -f -R $USER ~/.kube.
   
   Полезные команды:

проверить статус microk8s status --wait-ready;
подключиться к microK8s и получить информацию можно через команду microk8s command, например, microk8s kubectl get nodes;
включить addon можно через команду microk8s enable;
список addon microk8s status;
вывод конфигурации microk8s config;
проброс порта для подключения локально microk8s kubectl port-forward -n kube-system service/kubernetes-dashboard 10443:443.

```

1. `Устанавливаю microk8s`
```
alexey@dellalexey:~/dz/kuber-homeworks1$ sudo apt install snapd
Чтение списков пакетов… Готово
Построение дерева зависимостей… Готово
Чтение информации о состоянии… Готово         
Следующие пакеты будут обновлены:
  snapd
Обновлено 1 пакетов, установлено 0 новых пакетов, для удаления отмечено 0 пакетов, и 225 пакетов не обновлено.
Необходимо скачать 32,3 MB архивов.
После данной операции объём занятого дискового пространства возрастёт на 7 991 kB.
Пол:1 http://archive.ubuntu.com/ubuntu noble-updates/main amd64 snapd amd64 2.68.5+ubuntu24.04.1 [32,3 MB]
Получено 32,3 MB за 46с (698 kB/s)                                                                                                               
(Чтение базы данных … на данный момент установлено 199354 файла и каталога.)
Подготовка к распаковке …/snapd_2.68.5+ubuntu24.04.1_amd64.deb …
Распаковывается snapd (2.68.5+ubuntu24.04.1) на замену (2.66.1+24.04) …
Настраивается пакет snapd (2.68.5+ubuntu24.04.1) …
snapd.failure.service is a disabled or a static unit not running, not starting it.
snapd.snap-repair.service is a disabled or a static unit not running, not starting it.
Обрабатываются триггеры для gnome-menus (3.36.0-1.1ubuntu3) …
Обрабатываются триггеры для man-db (2.12.0-4build2) …
Обрабатываются триггеры для dbus (1.14.10-4ubuntu4.1) …
Обрабатываются триггеры для desktop-file-utils (0.27-2build1) …
alexey@dellalexey:~/dz/kuber-homeworks1$ sudo snap install microk8s --classic
2025-09-07T22:45:27+03:00 INFO task ignored
microk8s (1.32/stable) v1.32.3 от Canonical✓ installed
alexey@dellalexey:~/dz/kuber-homeworks1$ sudo usermod -a -G microk8s $USER
alexey@dellalexey:~/dz/kuber-homeworks1$ sudo chown -f -R $USER ~/.kube
alexey@dellalexey:~/dz/kuber-homeworks1$ microk8s status --wait-ready
Insufficient permissions to access MicroK8s.
You can either try again with sudo or add the user alexey to the 'microk8s' group:

    sudo usermod -a -G microk8s alexey
    sudo chown -R alexey ~/.kube

After this, reload the user groups either via a reboot or by running 'newgrp microk8s'.
alexey@dellalexey:~/dz/kuber-homeworks1$ mkdir -p ~/.kube
alexey@dellalexey:~/dz/kuber-homeworks1$ sudo chown -f -R $USER ~/.kube
alexey@dellalexey:~/dz/kuber-homeworks1$ chmod 0700 ~/.kube
alexey@dellalexey:~/dz/kuber-homeworks1$ microk8s status --wait-ready
Insufficient permissions to access MicroK8s.
You can either try again with sudo or add the user alexey to the 'microk8s' group:

    sudo usermod -a -G microk8s alexey
    sudo chown -R alexey ~/.kube

After this, reload the user groups either via a reboot or by running 'newgrp microk8s'.
alexey@dellalexey:~/dz/kuber-homeworks1$ sudo microk8s status --wait-ready
microk8s is running
high-availability: no
  datastore master nodes: 127.0.0.1:19001
  datastore standby nodes: none
addons:
  enabled:
    dns                  # (core) CoreDNS
    ha-cluster           # (core) Configure high availability on the current node
    helm                 # (core) Helm - the package manager for Kubernetes
    helm3                # (core) Helm 3 - the package manager for Kubernetes
  disabled:
    cert-manager         # (core) Cloud native certificate management
    cis-hardening        # (core) Apply CIS K8s hardening
    community            # (core) The community addons repository
    dashboard            # (core) The Kubernetes dashboard
    gpu                  # (core) Alias to nvidia add-on
    host-access          # (core) Allow Pods connecting to Host services smoothly
    hostpath-storage     # (core) Storage class; allocates storage from host directory
    ingress              # (core) Ingress controller for external access
    kube-ovn             # (core) An advanced network fabric for Kubernetes
    mayastor             # (core) OpenEBS MayaStor
    metallb              # (core) Loadbalancer for your Kubernetes cluster
    metrics-server       # (core) K8s Metrics Server for API access to service metrics
    minio                # (core) MinIO object storage
    nvidia               # (core) NVIDIA hardware (GPU and network) support
    observability        # (core) A lightweight observability stack for logs, traces and metrics
    prometheus           # (core) Prometheus operator for monitoring and logging
    rbac                 # (core) Role-Based Access Control for authorisation
    registry             # (core) Private image registry exposed on localhost:32000
    rook-ceph            # (core) Distributed Ceph storage using Rook
    storage              # (core) Alias to hostpath-storage add-on, deprecated
alexey@dellalexey:~/dz/kuber-homeworks1$ 
```
server: https://192.168.1.140:16443
```
kubectl -n kube-system create token admin-user
serviceaccount/admin-user created
clusterrolebinding.rbac.authorization.k8s.io/admin-user-binding created
eyJhbGciOiJSUzI1NiIsImtpZCI6IjA2R2pBdHNaeXNacDdfbXl3SHU3NmJfUU9hb3EzS3Eta2JDQXF3TFk0TWcifQ.eyJhdWQiOlsiaHR0cHM6Ly9rdWJlcm5ldGVzLmRlZmF1bHQuc3ZjIl0sImV4cCI6MTc1NzI4MDgzNiwiaWF0IjoxNzU3Mjc3MjM2LCJpc3MiOiJodHRwczovL2t1YmVybmV0ZXMuZGVmYXVsdC5zdmMiLCJqdGkiOiJmNGYzYTVhMC04Y2QzLTRjMzYtYjQ4ZS01MmIzODAwYzBhOTIiLCJrdWJlcm5ldGVzLmlvIjp7Im5hbWVzcGFjZSI6Imt1YmUtc3lzdGVtIiwic2VydmljZWFjY291bnQiOnsibmFtZSI6ImFkbWluLXVzZXIiLCJ1aWQiOiJiNzc0NDM2ZC0xMzQxLTQ2NDItODVkMC03MzM5YTUyZjc5MWUifX0sIm5iZiI6MTc1NzI3NzIzNiwic3ViIjoic3lzdGVtOnNlcnZpY2VhY2NvdW50Omt1YmUtc3lzdGVtOmFkbWluLXVzZXIifQ.HvJSdV_E8UsQxigljk-dGqvl0JR6SvjDbMhEfMbrEN8sWBAbXK52FXBMO-86swinTdrSyx4MDV2M977EW-5lY4PUhQm1n0Rff4ulQDEdksaC9798cuMLQgSLOPkAr7cxQFpb1bxMeqi5zt1imLyQxfewHIfBB-r6p7f1Jsx79YNqpobKHQGxeODujglP-4wJ1TbmVa0zFu3YxObm5jpkh6lDvHbqXgdbAtrNXIANz3QMHimIoZ-OkdkWX2c8MwrZNSv3fqRk0eHNQ5pix0ejr-H07dweSwEqMg5k8BeKA3DlrWrb0vt-NLM_I12GOhG-PfWjhWINI5obAJYCjVN_QA
```
2. `Что проделано`
```
sudo apt update
sudo apt install snapd -y
sudo snap install microk8s --classic
sudo usermod -aG microk8s $USER
sudo chown -R $USER ~/.kube
newgrp microk8s

затем 
microk8s status --wait-ready

Вывод успешный
Проверка состояние кластера kubectl get nodes -o wide
Вывод успешный

alexey@dellalexey:~/dz/kuber-homeworks1$ kubectl get nodes -o wide
NAME         STATUS   ROLES    AGE   VERSION   INTERNAL-IP     EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION      CONTAINER-RUNTIME
dellalexey   Ready    <none>   55m   v1.32.3   192.168.1.140   <none>        Ubuntu 24.04.2 LTS   6.14.0-28-generic   containerd://1.6.36

```

3. `Dashboard:Запущен через port-forward:`

```
microk8s kubectl -n kube-system port-forward svc/kubernetes-dashboard 10443:443

https://127.0.0.1:10443
```
![1](https://github.com/Foxbeerxxx/kuber-homeworks1/blob/main/img/img1.png)


4. `Установка kubectl:`
```
curl -LO "https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl

Автодополнение:

source <(kubectl completion bash)
echo "source <(kubectl completion bash)" >> ~/.bashrc

```
5. `Подключение kubectl к MicroK8s:`
```
microk8s config > ~/.kube/config
kubectl cluster-info
```

6. `Пробуем запускаться , генерируем токен и вставляем`
```
microk8s kubectl -n kube-system port-forward svc/kubernetes-dashboard 10443:443

В браузере
https://127.0.0.1:10443
```
7. `Создание serviceaccount и токена для Dashboard`
```
kubectl -n kube-system create serviceaccount admin-user
kubectl create clusterrolebinding admin-user-binding \
  --clusterrole=cluster-admin --serviceaccount=kube-system:admin-user
kubectl -n kube-system create token admin-user


мой токен 
eyJhbGciOiJSUzI1NiIsImtpZCI6IjA2R2pBdHNaeXNacDdfbXl3SHU3NmJfUU9hb3EzS3Eta2JDQXF3TFk0TWcifQ.eyJhdWQiOlsiaHR0cHM6Ly9rdWJlcm5ldGVzLmRlZmF1bHQuc3ZjIl0sImV4cCI6MTc1NzI4MDgzNiwiaWF0IjoxNzU3Mjc3MjM2LCJpc3MiOiJodHRwczovL2t1YmVybmV0ZXMuZGVmYXVsdC5zdmMiLCJqdGkiOiJmNGYzYTVhMC04Y2QzLTRjMzYtYjQ4ZS01MmIzODAwYzBhOTIiLCJrdWJlcm5ldGVzLmlvIjp7Im5hbWVzcGFjZSI6Imt1YmUtc3lzdGVtIiwic2VydmljZWFjY291bnQiOnsibmFtZSI6ImFkbWluLXVzZXIiLCJ1aWQiOiJiNzc0NDM2ZC0xMzQxLTQ2NDItODVkMC03MzM5YTUyZjc5MWUifX0sIm5iZiI6MTc1NzI3NzIzNiwic3ViIjoic3lzdGVtOnNlcnZpY2VhY2NvdW50Omt1YmUtc3lzdGVtOmFkbWluLXVzZXIifQ.HvJSdV_E8UsQxigljk-dGqvl0JR6SvjDbMhEfMbrEN8sWBAbXK52FXBMO-86swinTdrSyx4MDV2M977EW-5lY4PUhQm1n0Rff4ulQDEdksaC9798cuMLQgSLOPkAr7cxQFpb1bxMeqi5zt1imLyQxfewHIfBB-r6p7f1Jsx79YNqpobKHQGxeODujglP-4wJ1TbmVa0zFu3YxObm5jpkh6lDvHbqXgdbAtrNXIANz3QMHimIoZ-OkdkWX2c8MwrZNSv3fqRk0eHNQ5pix0ejr-H07dweSwEqMg5k8BeKA3DlrWrb0vt-NLM_I12GOhG-PfWjhWINI5obAJYCjVN_QA
```
![2](https://github.com/Foxbeerxxx/kuber-homeworks1/blob/main/img/img2.png)