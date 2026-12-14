# Домашнее задание к занятию "Сетевое взаимодействие в Kubernetes" - `Вялов Владислав`

Создать Deployment приложения, состоящего из двух контейнеров — nginx и multitool. Решить возникшую ошибку.
После запуска увеличить количество реплик работающего приложения до 2.
Продемонстрировать количество подов до и после масштабирования.
Создать Service, который обеспечит доступ до реплик приложений из п.1.
Создать отдельный Pod с приложением multitool и убедиться с помощью curl, что из пода есть доступ до приложений из п.1


Решение 



[deployment](deployment.yaml)

![alt text](img/1.png)

![alt text](img/2.png)


![alt text](img/3.png)

![alt text](img/4.png)

![alt text](img/5.png)


[service](service.yaml)

![alt text](img/6.png)

![alt text](img/7.png)


Создать Deployment приложения nginx и обеспечить старт контейнера только после того, как будет запущен сервис этого приложения.
Убедиться, что nginx не стартует. В качестве Init-контейнера взять busybox.
Создать и запустить Service. Убедиться, что Init запустился.
Продемонстрировать состояние пода до и после запуска сервиса.

Решение

[init-deployment](init-deployment.yaml)

![alt text](img/8.png)

[init-service](init-service.yaml)

![alt text](img/9.png)

![alt text](img/10.png)

![alt text](img/11.png)



