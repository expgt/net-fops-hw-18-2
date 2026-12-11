# Домашнее задание к занятию 14 «Средство визуализации Grafana»

---

## Обязательные задания

### Задание 1

1. Используя директорию [help](./help) внутри этого домашнего задания, запущена связка prometheus-grafana.

![1_1_1](https://github.com/expgt/net-fops-hw-18-2/blob/main/18_2_1_1_1.png)

2. Выполнен вход в веб-интерфейс grafana, используя авторизационные данные, указанные в манифесте docker-compose.

![1_1_2](https://github.com/expgt/net-fops-hw-18-2/blob/main/18_2_1_1_2.png)

3. Подключен поднятый prometheus, как источник данных.

![1_1_3](https://github.com/expgt/net-fops-hw-18-2/blob/main/18_2_1_1_3.png)

4. Скриншот веб-интерфейса grafana со списком подключенных Datasource.

![1_1_4](https://github.com/expgt/net-fops-hw-18-2/blob/main/18_2_1_1_4.png)

## Задание 2

Самостоятельно изучены ресурсы:

1. [PromQL tutorial for beginners and humans](https://valyala.medium.com/promql-tutorial-for-beginners-9ab455142085).
2. [Understanding Machine CPU usage](https://www.robustperception.io/understanding-machine-cpu-usage).
3. [Introduction to PromQL, the Prometheus query language](https://grafana.com/blog/2020/02/04/introduction-to-promql-the-prometheus-query-language/).

Создан Dashboard и в ней созданы Panels:

- утилизация CPU для nodeexporter (в процентах, 100-idle);

```
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

- CPULA 1/5/15;

```
node_load1
```
```
node_load5
```
```
node_load15
```

- количество свободной оперативной памяти;

```
node_memory_MemAvailable_bytes
```

- количество места на файловой системе.

```
node_filesystem_avail_bytes{mountpoint="/", fstype!~"tmpfs|fuse.lxcfs|squashfs|vfat"}
```

Скриншот получившейся Dashboard.

![1_2](https://github.com/expgt/net-fops-hw-18-2/blob/main/18_2_1_2.png)

## Задание 3

1. Созданы для каждой Dashboard подходящее правило alert
2. Скриншот итоговой Dashboard.

![1_3](https://github.com/expgt/net-fops-hw-18-2/blob/main/18_2_1_3.png)


## Задание 4

1. Произведено сохранение созданного Dashboard. Для этого в настройках Dashboard, выбрано в боковое меню «JSON MODEL». Далее скопировно отображаемое json-содержимое в отдельный файл и файл сохранен.
2. Листинг сохраненного файла.

[Dashboard_file](https://github.com/expgt/net-fops-hw-18-2/blob/main/dashboard.json)

---

## Задание повышенной сложности

Произведено cамостоятельное развертывание grafana, где в роли источника данных выступает prometheus, а сборщиком данных является node-exporter:

- grafana;
- prometheus-server;
- prometheus node-exporter.

Конфигурации, скрипты, манифесты, которые были использованы в процессе.

[monitoring_config](https://github.com/expgt/net-fops-hw-16-1/blob/main/monitoring)

Скриншот итоговой Dashboard.

![2_1](https://github.com/expgt/net-fops-hw-18-2/blob/main/18_2_2_1.png)

Создан канал нотификации Telegram, отправлены тестовые события.

![2_2_1](https://github.com/expgt/net-fops-hw-18-2/blob/main/18_2_2_2_1.png)

Скриншоты тестовых событий из каналов нотификаций.

![2_2_2](https://github.com/expgt/net-fops-hw-18-2/blob/main/18_2_2_2_2.png)
