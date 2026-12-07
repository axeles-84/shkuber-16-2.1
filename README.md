# ☸️ Домашнее задание 1.4: Организация хранилищ в Kubernetes

## 📑 Содержание
1. [Задание 1. Обмен данными через emptyDir](#-задание-1-обмен-данными-через-emptydir)
2. [Задание 2. Использование PV и PVC](#-задание-2-использование-pv-и-pvc)
3. [Задание 3. Использование StorageClass](#-задание-3-использование-storageclass)
4. [Заключение](#-заключение)

**Среда выполнения:** MicroK8s (команды с префиксом `microk8s kubectl`).

---

## 🚀 Задание 1. Обмен данными через emptyDir

**Задача:** Создать Deployment приложения, состоящего из контейнеров `busybox` и `multitool`, обменивающихся данными через общую директорию.

### 📄 Манифест `containers-data-exchange.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: data-exchange
spec:
  replicas: 1
  selector:
    matchLabels:
      app: data-exchange
  template:
    metadata:
      labels:
        app: data-exchange
    spec:
      containers:
      - name: busybox
        image: busybox
        command: ["/bin/sh", "-c"]
        args: ["while true; do date >> /shared/data.txt; sleep 5; done"]
        volumeMounts:
        - name: shared-data
          mountPath: /shared
      - name: multitool
        image: wbitt/network-multitool
        command: ["/bin/sh", "-c"]
        args: ["tail -f /shared/data.txt"]
        volumeMounts:
        - name: shared-data
          mountPath: /shared
      volumes:
      - name: shared-data
        emptyDir: {}
```

### 🖥️ Выполнение и результаты
Применяем манифест и проверяем описание пода, чтобы убедиться, что оба контейнера запущены:
```bash
microk8s kubectl apply -f containers-data-exchange.yaml
microk8s kubectl describe pod -l app=data-exchange
```
![Рисунок 1. Описание пода с двумя контейнерами](3.PNG)
*Рисунок 1. Описание пода с двумя контейнерами (busybox и multitool)*

Демонстрируем чтение файла из контейнера `multitool`:
```bash
microk8s kubectl exec -it <имя_пода> -c multitool -- tail -f /shared/data.txt
```
![Рисунок 2. Чтение файла через tail -f](4.PNG)
*Рисунок 2. Чтение файла /shared/data.txt*

---

## 💾 Задание 2. Использование PV и PVC

**Задача:** Создать Deployment, использующий локальный PersistentVolume (hostPath). Продемонстрировать поведение PV и файлов после удаления ресурсов.

### 📄 Манифест `pv-pvc.yaml`
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv
spec:
  capacity:
    storage: 1Gi
  volumeMode: Filesystem
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: /mnt/data
    type: DirectoryOrCreate
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: local-pvc
spec:
  volumeName: local-pv
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: data-exchange-pv
spec:
  replicas: 1
  selector:
    matchLabels:
      app: data-exchange-pv
  template:
    metadata:
      labels:
        app: data-exchange-pv
    spec:
      containers:
      - name: busybox
        image: busybox
        command: ["/bin/sh", "-c"]
        args: ["while true; do date >> /shared/data.txt; sleep 5; done"]
        volumeMounts:
        - name: shared-data
          mountPath: /shared
      - name: multitool
        image: wbitt/network-multitool
        command: ["/bin/sh", "-c"]
        args: ["tail -f /shared/data.txt"]
        volumeMounts:
        - name: shared-data
          mountPath: /shared
      volumes:
      - name: shared-data
        persistentVolumeClaim:
          claimName: local-pvc
```

### 🖥️ Выполнение и результаты

**Шаг 1:** Создаем ресурсы и проверяем статусы.
```bash
microk8s kubectl apply -f pv-pvc.yaml
microk8s kubectl get pv,pvc
```
![Рисунок 3. Создание PV и PVC](5.PNG)
*Рисунок 3. PV и PVC успешно созданы (статус Bound)*

**Шаг 2:** Чтение данных контейнером `multitool`.
```bash
microk8s kubectl exec -it <имя_пода> -c multitool -- tail -f /shared/data.txt
```
![Рисунок 4. Чтение данных из локального PV](6.PNG)
*Рисунок 4. Чтение данных из смонтированной директории*

**Шаг 3:** Удаляем Deployment и PVC. Проверяем статус PV:
```bash
microk8s kubectl delete deployment data-exchange-pv
microk8s kubectl delete pvc local-pvc
microk8s kubectl describe pv local-pv
```
![Рисунок 5. Статус PV после удаления PVC](7.PNG)
*Рисунок 5. PV перешел в статус Released*

> **💡 Пояснение:** PV перешел в статус `Released` благодаря политике `persistentVolumeReclaimPolicy: Retain`. Kubernetes не удаляет том и не очищает данные при отвязке от PVC. Том помечается как освобожденный и хранит данные до ручного вмешательства.

**Шаг 4:** Проверяем файл на ноде, удаляем PV и проверяем снова:
```bash
cat /mnt/data/data.txt
microk8s kubectl delete pv local-pv
cat /mnt/data/data.txt
```
![Рисунок 6. Проверка файла на ноде до и после удаления PV](8.PNG)
*Рисунок 6. Файл на диске ноды остается после удаления PV*

> **💡 Пояснение:** Удаление PV через `kubectl delete pv` удаляет только запись из кластера, но не стирает данные с `hostPath`. Поскольку `hostPath` — это обычная директория Linux, данные остаются на хосте, пока их не удалит пользователь.

---

## 📦 Задание 3. Использование StorageClass

**Задача:** Создать Deployment, использующий PVC на основе StorageClass.

### 📄 Манифест `sc.yaml`
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-storage-class
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv-sc
spec:
  capacity:
    storage: 1Gi
  volumeMode: Filesystem
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-storage-class
  hostPath:
    path: /mnt/data-sc
    type: DirectoryOrCreate
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: local-pvc-sc
spec:
  storageClassName: local-storage-class
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: data-exchange-sc
spec:
  replicas: 1
  selector:
    matchLabels:
      app: data-exchange-sc
  template:
    metadata:
      labels:
        app: data-exchange-sc
    spec:
      containers:
      - name: busybox
        image: busybox
        command: ["/bin/sh", "-c"]
        args: ["while true; do date >> /shared/data.txt; sleep 5; done"]
        volumeMounts:
        - name: shared-data
          mountPath: /shared
      - name: multitool
        image: wbitt/network-multitool
        command: ["/bin/sh", "-c"]
        args: ["tail -f /shared/data.txt"]
        volumeMounts:
        - name: shared-data
          mountPath: /shared
      volumes:
      - name: shared-data
        persistentVolumeClaim:
          claimName: local-pvc-sc
```

### 🖥️ Выполнение и результаты
Создаем StorageClass, PV и PVC, проверяем статусы:
```bash
microk8s kubectl apply -f sc.yaml
microk8s kubectl get sc
microk8s kubectl get pv,pvc
```
![Рисунок 7. Создание StorageClass и привязка PVC](9.PNG)
*Рисунок 7. Создан StorageClass, PVC связан с PV*

Проверяем статус пода:
```bash
microk8s kubectl get pods,pvc
```
![Рисунок 8. Под запущен, PVC в статусе Bound](10.PNG)
*Рисунок 8. Под запущен (Running 2/2), PVC в статусе Bound*

Чтение файла из `multitool`:
```bash
microk8s kubectl exec -it <имя_пода> -c multitool -- tail -f /shared/data.txt
```
![Рисунок 9. Чтение данных из тома StorageClass](11.PNG)
*Рисунок 9. Чтение данных через StorageClass*

---

## ✅ Заключение
Все три задания выполнены успешно. Настроен обмен данными через `emptyDir`, проверена работа `PersistentVolume` с политикой `Retain`, а также работа `StorageClass`.
