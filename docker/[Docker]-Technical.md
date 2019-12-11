# Host-Multiple-Websites-on-a-Single-Host-with-Docke

https://www.codeproject.com/Articles/1134611/Host-Multiple-Websites-on-a-Single-Host-with-Docke

> 您可以使用最后一个命令猜测，nginx-proxy容器在端口80上侦听，并且可以访问主机Docker套接字。通过提供Docker主机套接字，nginx-proxy容器将能够接收Docker事件（即容器创建，关闭等），并对它们做出反应。

> 在启动时，nginx-proxy容器将寻找VIRTUAL_HOST 设置了环境变量的容器，并为每个容器创建适当的基本Nginx配置文件。这些配置文件将告诉Nginx如何将传入的请求转发到这些容器。

> 然后，每次容器启动时，nginx-proxy将收到一个事件，并创建Nginx配置，以便服务容器应用程序并重新加载Nginx。