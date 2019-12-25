多次执行docker-compose，仍然可以通过-p参数，来将不同的container link到一起

比如：

docker-compose.ci.build.yml中有


    external_links:
      - mysql

程式中sql链接：

"DefaultConnection": "Server=mysql;Database=

在build的时候，sql仍然可以通过mysql来链接，即使用docker-compose创建的container名称叫 xxx_mysql_1