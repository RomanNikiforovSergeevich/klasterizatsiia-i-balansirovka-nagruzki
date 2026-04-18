# Домашнее задание к занятию `Кластеризация и балансировка нагрузки ` - `Никифоров Роман Сергеевич`


### Задание 1

	• Запустите два simple python сервера на своей виртуальной машине на разных портах 
    • Установите и настройте HAProxy, воспользуйтесь материалами к лекции по ссылке 
    • Настройте балансировку Round-robin на 4 уровне. 
    • На проверку направьте конфигурационный файл haproxy, скриншоты, где видно перенаправление запросов на разные серверы при обращении к HAProxy. 
     
haproxy_1.cfg:

```

global
	log /dev/log	local0
	log /dev/log	local1 notice
	chroot /var/lib/haproxy
	stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners
	stats timeout 30s
	user haproxy
	group haproxy
	daemon

defaults
	log	global
	mode	tcp
	option	tcplog
	option	dontlognull
        timeout connect 5000
        timeout client  50000
        timeout server  50000
	errorfile 400 /etc/haproxy/errors/400.http
	errorfile 403 /etc/haproxy/errors/403.http
	errorfile 408 /etc/haproxy/errors/408.http
	errorfile 500 /etc/haproxy/errors/500.http
	errorfile 502 /etc/haproxy/errors/502.http
	errorfile 503 /etc/haproxy/errors/503.http
	errorfile 504 /etc/haproxy/errors/504.http

listen stats
        bind                    :888
        mode                    http
        stats                   enable
        stats uri               /stats
        stats refresh           5s
        stats realm             Haproxy\ Statistics

frontend example
        mode tcp
        bind :8088
        default_backend web_servers

backend web_servers
        mode tcp
        balance roundrobin
        option httpchk
        http-check send meth GET uri /index.html
        server s1 127.0.0.1:8888 check
        server s2 127.0.0.1:9999 check

```

![Задание 1](/img/1.jpg)

---

### Задание 2

    • Запустите три simple python сервера на своей виртуальной машине на разных портах 
    • Настройте балансировку Weighted Round Robin на 7 уровне, чтобы первый сервер имел вес 2, второй - 3, а третий - 4 
    • HAproxy должен балансировать только тот http-трафик, который адресован домену example.local 
    • На проверку направьте конфигурационный файл haproxy, скриншоты, где видно перенаправление запросов на разные серверы при обращении к HAProxy c использованием домена example.local и без него.  

haproxy_2.cfg:

```

global
	log /dev/log	local0
	log /dev/log	local1 notice
	chroot /var/lib/haproxy
	stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners
	stats timeout 30s
	user haproxy
	group haproxy
	daemon

listen stats
        bind                    :888
        mode                    http
        stats                   enable
        stats uri               /stats
        stats refresh           5s
        stats realm             Haproxy\ Statistics

frontend example
        mode http
        bind :8088
	    acl ACL_example.local hdr(host) -i example.local
	    use_backend web_servers if ACL_example.local

backend web_servers
        mode http
        balance roundrobin
        option httpchk
        http-check send meth GET uri / ver HTTP/1.1
        http-check expect status 200
        server s1 127.0.0.1:7777 weight 2 check
        server s2 127.0.0.1:8888 weight 3 check
        server s3 127.0.0.1:9999 weight 4 check

```

![Задание 2](/img/2.jpg)
![Задание 2](/img/2_1.jpg)

---

### Задание 3
	
    • Настройте связку HAProxy + Nginx как было показано на лекции. 
    • Настройте Nginx так, чтобы файлы .jpg выдавались самим Nginx (предварительно разместите несколько тестовых картинок в директории /var/www/), а остальные запросы переадресовывались на HAProxy, который в свою очередь переадресовывал их на два Simple Python server. 
    • На проверку направьте конфигурационные файлы nginx, HAProxy, скриншоты с запросами jpg картинок и других файлов на Simple Python Server, демонстрирующие корректную настройку. 

haproxy_3.cfg:

```

global
	log /dev/log	local0
	log /dev/log	local1 notice
	chroot /var/lib/haproxy
	stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners
	stats timeout 30s
	user haproxy
	group haproxy
	daemon

listen stats
        bind                    :888
        mode                    http
        stats                   enable
        stats uri               /stats
        stats refresh           5s
        stats realm             Haproxy\ Statistics

frontend example
        mode http
        bind 127.0.0.1:8088
        default_backend web_servers

backend web_servers
        mode http
        balance roundrobin
        server s1 127.0.0.1:7777 check
        server s2 127.0.0.1:8888 check

```
nginx.conf:

```

upstream haproxy_server {
    server 127.0.0.1:8088;
}

server {
    listen 80;
    server_name example.local; 
    access_log /var/log/nginx/example-http.com-acess.log;
    error_log  /var/log/nginx/example-http.com-error.log;

    location ~* \.jpg$ {
        root /var/www/images; 
        try_files $uri =404;
    }

    location / {
        proxy_pass http://haproxy_server;
        proxy_set_header Host $host;
    }
}

```

![Задание 3](/img/3.jpg)

---

### Задание 4
	
    • Запустите 4 simple python сервера на разных портах. 
    • Первые два сервера будут выдавать страницу index.html вашего сайта example1.local (в файле index.html напишите example1.local) 
    • Вторые два сервера будут выдавать страницу index.html вашего сайта example2.local (в файле index.html напишите example2.local) 
    • Настройте два бэкенда HAProxy 
    • Настройте фронтенд HAProxy так, чтобы в зависимости от запрашиваемого сайта example1.local или example2.local запросы перенаправлялись на разные бэкенды HAProxy 
    • На проверку направьте конфигурационный файл HAProxy, скриншоты, демонстрирующие запросы к разным фронтендам и ответам от разных бэкендов. 

haproxy_4.cfg:

```

global
	log /dev/log	local0
	log /dev/log	local1 notice
	chroot /var/lib/haproxy
	stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners
	stats timeout 30s
	user haproxy
	group haproxy
	daemon

listen stats
        bind                    :888
        mode                    http
        stats                   enable
        stats uri               /stats
        stats refresh           5s
        stats realm             Haproxy\ Statistics

frontend example
        bind *:8088
    mode http

    acl host_example1 hdr(host) -i example1.local
    acl host_example2 hdr(host) -i example2.local

    use_backend group_one if host_example1
    use_backend group_two if host_example2

backend group_one
    mode http
    balance roundrobin
    server s1-Server1 127.0.0.1:7771 check
    server s2-Server1 127.0.0.1:7772 check

backend group_two
    mode http
    balance roundrobin
    server s3-Server2 127.0.0.1:8881 check
    server s4-Server2 127.0.0.1:8882 check

```

![Задание 4](/img/4_1.jpg)
![Задание 4](/img/4_2.jpg)
![Задание 4](/img/4_3.jpg)

---
