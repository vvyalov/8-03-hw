# Домашнее задание к занятию "Настройка приложений и управление доступом в Kubernetes" - `Вялов Владислав`


Задача
Развернуть приложение (nginx + multitool), решить проблему конфигурации через ConfigMap и подключить веб-страницу.

Решение 

[deployment_nginx_multitool](deployment_nginx_multitool.yml)


[configmap](configmap-web.yaml)


![alt text](img/1.png)



Задача
Развернуть приложение с доступом по HTTPS, используя самоподписанный сертификат.

Решение


[secret_tls_https](secret_tls_https.yaml)

[ingress](ingress-web.yaml)

![alt text](img/2.png)



Задача
Создать пользователя с ограниченными правами (только просмотр логов и описания подов).

Решение

[role](role.yaml)

[role-binding](role-binding.yaml)

openssl genrsa -out developer.key 2048
openssl req -new -key developer.key -out developer.csr -subj "/CN=Bob"
cp ./ca.key /home/sadmin/netology-hw/k8s/hw-k8s-06/manifests
cp ./ca.crt /home/sadmin/netology-hw/k8s/hw-k8s-06/manifests
openssl x509 -req -in developer.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out developer.crt -days 365
k config set-credentials Bob --client-certificate=developer.crt --client-key=developer.key --embed-certs=true

![alt text](img/7.png)

![alt text](img/3.png)

![alt text](img/4.png)

![alt text](img/5.png)

![alt text](img/6.png)


