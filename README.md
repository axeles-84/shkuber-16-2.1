# ☸️ Домашнее задание 1.4: Организация хранилищ в Kubernetes

## 📑 Оглавление
* [Введение](#-введение)
* [Задание 1. Обмен данными через emptyDir](#-задание-1-обмен-данными-через-emptydir)
* [Задание 2. Использование PV и PVC](#-задание-2-использование-pv-и-pvc)
* [Задание 3. Использование StorageClass](#-задание-3-использование-storageclass)
* [Заключение](#-заключение)

---

## 📝 Введение
В рамках выполнения домашнего задания было развернуто приложение, состоящее из двух контейнеров: **busybox** (генерирует данные и записывает их в файл каждые 5 секунд) и **multitool** (читает эти данные). Обмен данными реализован через три типа хранилищ: `emptyDir`, `PersistentVolume (PV)` / `PersistentVolumeClaim (PVC)` и `StorageClass`.

**Среда выполнения:** MicroK8s (команды выполняются с префиксом `microk8s kubectl`).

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
        args:
          - "while true; do date >> /shared/data.txt; sleep 5; done"
        volumeMounts:
        - name: shared-data
          mountPath: /shared
      - name: multitool
        image: wbitt/network-multitool
        command: ["/bin/sh", "-c"]
        args:
          - "tail -f /shared/data.txt"
        volumeMounts:
        - name: shared-data
          mountPath: /shared
      volumes:
      - name: shared-data
        emptyDir: {}
