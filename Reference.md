
[Config Server ง่าย ๆ ด้วย NGINX ตอนที่ 1 – Fungjai – Medium](https://medium.com/fungjai/config-server-%E0%B8%87%E0%B9%88%E0%B8%B2%E0%B8%A2-%E0%B9%86-%E0%B8%94%E0%B9%89%E0%B8%A7%E0%B8%A2-nginx-%E0%B8%95%E0%B8%AD%E0%B8%99%E0%B8%97%E0%B8%B5%E0%B9%88-1-35de8acf4d29)[9](https://medium.com/fungjai/config-server-%E0%B8%87%E0%B9%88%E0%B8%B2%E0%B8%A2-%E0%B9%86-%E0%B8%94%E0%B9%89%E0%B8%A7%E0%B8%A2-nginx-%E0%B8%95%E0%B8%AD%E0%B8%99%E0%B8%97%E0%B8%B5%E0%B9%88-1-35de8acf4d29)

[GitHub - artdvp/nginx_multisite: nginx multi site](https://github.com/artdvp/nginx_multisite)

**1. Docker**

```sh
$ curl -fsSL get.docker.com -o get-docker.sh
$ sh get-docker.sh
```

**2. Docker Compose**

```sh
$ sudo curl -L  https://github.com/docker/compose/releases/download/1.17.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
$ sudo chmod +x /usr/local/bin/docker-compose
```

3\. Create file

```sh
$ sudo bash 
สร้าง folder และสร้างไฟล์ตามนี้ครับ
website --
         |
         nginx --
                |
                 -- nginx.conf
                 -- conf.d
                         |
                         -- site_a.conf
                         -- site_b.conf
         |
         site_a --
                 |
                 -- index.html
         |
         site_b --
                 |
                 -- index.html
         |
         docker-compose.yml
```

แก้ไขไฟล์ตามนี้ครับ

**nginx/nginx.conf**

```
events {
  worker_connections  1024;
}
http {
  server {
    listen 80;
    server_name localhost;
root /var/www/html/website;
    index index.html;
  }
}
```

**nginx/conf.d/site_a.conf**

```
server {
   listen       80;
   server_name  a.site.com;
   location / {
       root   /usr/share/nginx/html;
       index  index.html index.htm;
       proxy_pass http://site_a;
   }
}
```

**nginx/conf.d/site_b.conf**

```
server {
   listen       80;
   server_name  b.site.com;
   location / {
       root   /usr/share/nginx/html;
       index  index.html index.htm;
       proxy_pass http://site_b;
   }
}
```

**site_a/index.html**

```html
<h1> Hello Site A </h1>
```

**site_b/index.html**

```html
<h1> Hello Site B </h1>
```

**docker-compose.yml**

```yml
version: '2'
services:
  site_a:
    image: nginx:1.13.0-alpine
    container_name: site_a
    ports:
      - "8080:80"
    volumes:
      - ./site_a:/var/www/html/website
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
site_b:
    image: nginx:1.13.0-alpine
    container_name: site_b
    ports:
      - "8081:80"
    volumes:
      - ./site_b:/var/www/html/website
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
docker_proxy:
    image: nginx
    container_name: docker_proxy
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d
    ports:
      - "80:80"
```

หลังจากแก้ไขไฟล์ตามด้านบนแล้ว

```sh
$ docker-compose up -d
$ docker ps
```

หลังจากนั้นเปิด Browser แล้วใส่ URL

— 127.0.0.1 จะได้หน้า Welcome to nginx

— 127.0.0.1:8080 จะได้หน้า Hello Site A

— 127.0.0.1:8081 จะได้หน้า Hello Site B

เราเคยกำหนด url a.site.com และ b.site.com ที่ไฟล์ site_a.conf และ site_b.conf

แต่เรายังไม่สามารถเข้าเพราะยังไม่ได้ตั้งชื่อ host

```sh
$ vim /etc/hosts
```

เพิ่ม a.site.com และ b.site.com ต่อจากท้าย localhost