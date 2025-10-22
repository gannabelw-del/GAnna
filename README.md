# GAnna
Assessment/Linux
docker pull mysql:5.7
docker pull wordpress:latest


docker run -d --name mysql_container \
-e MYSQL_ROOT_PASSWORD=admin123 \
-e MYSQL_DATABASE=wordpress_db \
-e MYSQL_USER=wq_user \
-e MYSQL_PASSWORD=wp_pass \
mysql1:5.7

docker run -d --name wordpress_container \
-p 80:80 \
-e WORDPRESS_DB_HOST=mysql_container:3306 \
-e WORDPRESS_DB_USER=wq_user \
-e WORDPRESS_DB_PASSWORD=wq_pass \
-e WORDPRESS_DB_NAME=wordpress_db \
--link mysql_container:mysql \
