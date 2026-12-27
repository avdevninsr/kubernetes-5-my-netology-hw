# Домашнее задание к занятию «Хранение в K8s»
Часть ответов вместо скриншотов представлю кодом из терминала, потому что нет времени скринить, да и не вижу смысла скринить консоль. Также были проброшены постоянные нестандартные порты наружу для дополнительной проверки работоспособности.
## Задание 1
Создаём манифест [containers-data-exchange.yaml](project/1/containers-data-exchange.yaml).
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ nano containers-data-exchange.yaml
```
Поднимаем поды:
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ kubectl apply -f containers-data-exchange.yaml
deployment.apps/data-exchange created
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ kubectl get pods
NAME                           READY   STATUS    RESTARTS   AGE
data-exchange-df46b8d9-lzrhq   2/2     Running   0          14s
```
Описание пода с контейнерами:
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ kubectl describe pods data-exchange
Name:             data-exchange-df46b8d9-lzrhq
Namespace:        default
Priority:         0
Service Account:  default
Node:             ubuntu/192.168.0.2
Start Time:       Sun, 27 Dec 2026 11:46:09 +0400
Labels:           app=data-exchange
                  pod-template-hash=df46b8d9
Annotations:      cni.projectcalico.org/containerID: 92ae560c65bdda2e57a959afa4e644673d532f1a4a862af5627c0b4b4507f02c
                  cni.projectcalico.org/podIP: 10.1.243.207/32
                  cni.projectcalico.org/podIPs: 10.1.243.207/32
Status:           Running
IP:               10.1.243.207
IPs:
  IP:           10.1.243.207
Controlled By:  ReplicaSet/data-exchange-df46b8d9
Containers:
  busybox:
    Container ID:  containerd://8d76a616b0371eb279a8f21e5b048c47d185c67993f1a51885860d4d0c6c94d9
    Image:         busybox:1.36
    Image ID:      docker.io/library/busybox@sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662
    Port:          <none>
    Host Port:     <none>
    Command:
      /bin/sh
      -c
    Args:
      while true; do
        echo "$(date '+%Y-%m-%d %H:%M:%S') - hello from busybox" >> /shared/data.txt
        sleep 5
      done
    State:          Running
      Started:      Sun, 27 Dec 2026 11:46:10 +0400
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /shared from shared-data (rw)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-brd7s (ro)
  multitool:
    Container ID:   containerd://7302a6895cd7a42a4d8190f293ff5506f8ef8dd1ce6d391dc42a5f41ce4bf9a4
    Image:          wbitt/network-multitool
    Image ID:       docker.io/wbitt/network-multitool@sha256:98d24ba5e94c74b153603dc4022aa15100ce33bccf7d0d59f8c2a3e088c90471
    Port:           18080/TCP (http-custom)
    Host Port:      18080/TCP (http-custom)
    State:          Running
      Started:      Sun, 27 Dec 2026 11:46:11 +0400
    Ready:          True
    Restart Count:  0
    Environment:
      HTTP_PORT:   18080
      HTTPS_PORT:  18440
    Mounts:
      /shared from shared-data (rw)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-brd7s (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
  shared-data:
    Type:       EmptyDir (a temporary directory that shares a pod's lifetime)
    Medium:
    SizeLimit:  <unset>
  kube-api-access-brd7s:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  43s   default-scheduler  Successfully assigned default/data-exchange-df46b8d9-lzrhq to ubuntu
  Normal  Pulled     42s   kubelet            spec.containers{busybox}: Container image "busybox:1.36" already present on machine and can be accessed by the pod
  Normal  Created    42s   kubelet            spec.containers{busybox}: Container created
  Normal  Started    42s   kubelet            spec.containers{busybox}: Container started
  Normal  Pulling    42s   kubelet            spec.containers{multitool}: Pulling image "wbitt/network-multitool"
  Normal  Pulled     41s   kubelet            spec.containers{multitool}: Successfully pulled image "wbitt/network-multitool" in 1.097s (1.097s including waiting). Image size: 26477354 bytes.
  Normal  Created    41s   kubelet            spec.containers{multitool}: Container created
  Normal  Started    41s   kubelet            spec.containers{multitool}: Container started
```
Чтение содержимого файла. Команда выполняется бесконечно, поэтому её необходимо прервать Ctrl+C:
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ kubectl exec -it deploy/data-exchange -c multitool -- tail -f /shared/data.txt
2026-12-27 07:48:15 - hello from busybox
2026-12-27 07:48:20 - hello from busybox
2026-12-27 07:48:25 - hello from busybox
2026-12-27 07:48:30 - hello from busybox
2026-12-27 07:48:35 - hello from busybox
2026-12-27 07:48:40 - hello from busybox
2026-12-27 07:48:45 - hello from busybox
2026-12-27 07:48:50 - hello from busybox
2026-12-27 07:48:55 - hello from busybox
2026-12-27 07:49:00 - hello from busybox
2026-12-27 07:49:05 - hello from busybox
2026-12-27 07:49:10 - hello from busybox
2026-12-27 07:49:15 - hello from busybox
2026-12-27 07:49:20 - hello from busybox
2026-12-27 07:49:25 - hello from busybox
2026-12-27 07:49:30 - hello from busybox
2026-12-27 07:49:35 - hello from busybox
2026-12-27 07:49:40 - hello from busybox
2026-12-27 07:49:45 - hello from busybox
2026-12-27 07:49:50 - hello from busybox
2026-12-27 07:49:55 - hello from busybox
2026-12-27 07:50:00 - hello from busybox
2026-12-27 07:50:05 - hello from busybox
2026-12-27 07:50:10 - hello from busybox
2026-12-27 07:50:15 - hello from busybox
2026-12-27 07:50:20 - hello from busybox
2026-12-27 07:50:25 - hello from busybox
```
Дополнительная проверка доступности с внешнего узла:
```
tankist@zabbix-vm:~$ curl 192.168.0.2:18080
WBITT Network MultiTool (with NGINX) - data-exchange-df46b8d9-lzrhq - 10.1.243.207 - HTTP: 18080 , HTTPS: 18440 . (Formerly praqma/network-multitool)
```
## Задание 2
Создаём манифест [pv-pvc.yaml](project/2/pv-pvc.yaml).
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ nano pv-pvc.yaml
```
Поднимаем инфраструктуру:
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ kubectl apply -f pv-pvc.yaml
persistentvolume/local-pv created
persistentvolumeclaim/local-pvc created
deployment.apps/pv-data-exchange created
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ kubectl get pv,pvc,pods
NAME                        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM               STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
persistentvolume/local-pv   1Gi        RWO            Retain           Bound    default/local-pvc   manual         <unset>                          11s
NAME                              STATUS   VOLUME     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/local-pvc   Bound    local-pv   1Gi        RWO            manual         <unset>                 11s
NAME                                    READY   STATUS    RESTARTS   AGE
pod/data-exchange-df46b8d9-lzrhq        2/2     Running   0          69m
pod/pv-data-exchange-787d6b68d9-bg8kw   2/2     Running   0          11s
```
Демонстрация чтения файла. Программа рабтает постоянно, поэтому команда постоянно выводит результат, и её надо принудительно прерывать с помощью Ctrl+C.
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ kubectl exec -it deploy/pv-data-exchange -c multitool -- tail -f /shared/pv-data.txt
2026-12-27 09:01:21 - persistent data from busybox
2026-12-27 09:01:26 - persistent data from busybox
2026-12-27 09:01:31 - persistent data from busybox
2026-12-27 09:01:36 - persistent data from busybox
2026-12-27 09:01:41 - persistent data from busybox
2026-12-27 09:01:46 - persistent data from busybox
2026-12-27 09:01:51 - persistent data from busybox
2026-12-27 09:01:56 - persistent data from busybox
2026-12-27 09:02:01 - persistent data from busybox
2026-12-27 09:02:06 - persistent data from busybox
2026-12-27 09:02:11 - persistent data from busybox
2026-12-27 09:02:16 - persistent data from busybox
2026-12-27 09:02:21 - persistent data from busybox
2026-12-27 09:02:26 - persistent data from busybox
2026-12-27 09:02:31 - persistent data from busybox
2026-12-27 09:02:36 - persistent data from busybox
2026-12-27 09:02:41 - persistent data from busybox
2026-12-27 09:02:46 - persistent data from busybox
2026-12-27 09:02:51 - persistent data from busybox
2026-12-27 09:02:56 - persistent data from busybox
2026-12-27 09:03:01 - persistent data from busybox
2026-12-27 09:03:06 - persistent data from busybox
2026-12-27 09:03:11 - persistent data from busybox
```
Удаляем Deployment и PVC, после чего проверяем описание PV:
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ kubectl delete deployment pv-data-exchange
deployment.apps "pv-data-exchange" deleted from default namespace
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ kubectl delete pvc local-pvc
persistentvolumeclaim "local-pvc" deleted from default namespace
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ kubectl describe pv local-pv
Name:            local-pv
Labels:          <none>
Annotations:     pv.kubernetes.io/bound-by-controller: yes
Finalizers:      [kubernetes.io/pv-protection]
StorageClass:    manual
Status:          Released
Claim:           default/local-pvc
Reclaim Policy:  Retain
Access Modes:    RWO
VolumeMode:      Filesystem
Capacity:        1Gi
Node Affinity:   <none>
Message:
Source:
    Type:          HostPath (bare host directory volume)
    Path:          /tmp/k8s-pv-data
    HostPathType:  DirectoryOrCreate
Events:            <none>
```
После удаления PVC статус local-pv сменился с Bound на Released (освобождён, но не очищен и не готов к новой автоматической привязке). Так произошло потому, что в манифесте задана политика persistentVolumeReclaimPolicy: Retain: Kubernetes сохраняет данные в томе и блокирует его повторное использование другими PVC до ручной очистки администратором.</br>
Демонстрируем сохранность фала на локальном диске, до и после удаления PV.
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ cat /tmp/k8s-pv-data/pv-data.txt 1> 'Задание 2 Шаг 4.txt'
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ kubectl delete pv local-pv
persistentvolume "local-pv" deleted
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ ls -la /tmp/k8s-pv-data/ 1>> 'Задание 2 Шаг 4.txt'
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ cat /tmp/k8s-pv-data/pv-data.txt 1>> 'Задание 2 Шаг 4.txt'
```
Для удобства результаты выведены в текстовый [файл](project/2/%D0%97%D0%B0%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5%202%20%D0%A8%D0%B0%D0%B3%204.txt). Результат ДО и результат ПОСЛЕ разделены выводом команды на проверку списка и свойств фалов в директории.</br>
Файл /tmp/k8s-pv-data/pv-data.txt со всеми записями полностью сохранился на диске ноды и после удаления PVC, и после удаления самого объекта PV. Удаление объекта PersistentVolume в Kubernetes удаляет только метаданные (описание тома) из API кластера, но не затрагивает физическую директорию на хосте при использовании hostPath с политикой Retain.
## Задание 3
Создаём манифест [sc.yaml](project/3/sc.yaml).
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ nano sc.yaml
```
Поднимаем инфраструктуру командой
```
kubectl get sc,pv,pvc,pods
```
Проверяем что она запустилась:
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ kubectl get sc,pv,pvc,pods
NAME                                                      PROVISIONER            RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
storageclass.storage.k8s.io/custom-local-sc               microk8s.io/hostpath   Delete          WaitForFirstConsumer   false                  4m28s
storageclass.storage.k8s.io/microk8s-hostpath (default)   microk8s.io/hostpath   Delete          WaitForFirstConsumer   false                  49d
NAME                                                        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM            STORAGECLASS      VOLUMEATTRIBUTESCLASS   REASON   AGE
persistentvolume/pvc-10b334ea-743f-4f12-a3b7-e9280bd2edb9   1Gi        RWO            Delete           Bound    default/sc-pvc   custom-local-sc   <unset>                          4m17s
NAME                           STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS      VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/sc-pvc   Bound    pvc-10b334ea-743f-4f12-a3b7-e9280bd2edb9   1Gi        RWO            custom-local-sc   <unset>                 4m28s
NAME                                   READY   STATUS    RESTARTS   AGE
pod/data-exchange-df46b8d9-lzrhq       2/2     Running   0          155m
pod/sc-data-exchange-8995f9b67-vzgfh   2/2     Running   0          4m28s
```
Команда на чтение файла работает бесконечно до тех пор, пока активна инфраструктура, поэтому останавливаем её (команду) принудительно с помощью Ctrl+C.
```
tankist@ubuntu:~/tankist-kubernetes/tankist-kubernetes-hw-5$ kubectl exec -it deploy/sc-data-exchange -c multitool -- tail -f /shared/sc-data.txt
2026-12-27 10:21:52 - dynamic SC data from busybox
2026-12-27 10:21:57 - dynamic SC data from busybox
2026-12-27 10:22:02 - dynamic SC data from busybox
2026-12-27 10:22:07 - dynamic SC data from busybox
2026-12-27 10:22:12 - dynamic SC data from busybox
2026-12-27 10:22:18 - dynamic SC data from busybox
2026-12-27 10:22:23 - dynamic SC data from busybox
2026-12-27 10:22:28 - dynamic SC data from busybox
2026-12-27 10:22:33 - dynamic SC data from busybox
2026-12-27 10:22:38 - dynamic SC data from busybox
2026-12-27 10:22:43 - dynamic SC data from busybox
2026-12-27 10:22:48 - dynamic SC data from busybox
2026-12-27 10:22:53 - dynamic SC data from busybox
2026-12-27 10:22:58 - dynamic SC data from busybox
2026-12-27 10:23:03 - dynamic SC data from busybox
```
Дополнительная проверка доступа к мультитулу с внешенго узла:
```
tankist@zabbix-vm:~$ curl 192.168.0.2:18083
WBITT Network MultiTool (with NGINX) - sc-data-exchange-8995f9b67-vzgfh - 10.1.243.208 - HTTP: 18083 , HTTPS: 18443 . (Formerly praqma/network-multitool)
```