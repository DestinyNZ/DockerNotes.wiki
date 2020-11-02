docker cp templated-theory.zip   v2ray:/usr/share/nginx/html/ 

docker exec –i –t  


docker exec -i -t ID  bash  #进入dockers容器 

sudo docker exec -ti -u root 7509371edd48 bash 授权docker容器root权限 

解决方案 

①、一刀切，直接通过--privileged赋予全部最高权限 

A) docker 命令行启动方式下，配置–privileged，范例： 

[root@localhost ~]# docker run -it --privileged --name mycentos centos:latest /bin/bash 

B) docker-compose.yml下，在service_name->app_name下配置： 

privileged: true 

②、仅通过--cap-add赋予时钟修改权限 

A) docker 命令行启动方式下，范例： 

docker run -it --cap-add SYS_TIME --rm --name mycentos centos:lastest /bin/bash 
 

docker run -i -t --name certbot certbot/certbot -d destinynz.gq 