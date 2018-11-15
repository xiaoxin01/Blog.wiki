> 文本介绍如何使用Prometheus来监控kubernetes群组

kubernetes集群搭建好以后，监控其健康状况便是一件重要的事情。官方提供了可以监控的方法：

[Tools for Monitoring Resources](https://kubernetes.io/docs/tasks/debug-application-cluster/resource-usage-monitoring/){:target="_blank"}

下面介绍如何使用Prometheus：

# 安装 helm

参考：[kubernetes使用helm部署服务](http://www.supperxin.com/Coding/Details/install-service-using-helm-in-kubernetes)

# 安装 Prometheus

```bash
# Install helm https://docs.helm.sh/using_helm/ then run:
helm repo add coreos https://s3-eu-west-1.amazonaws.com/coreos-charts/stable/
helm install coreos/prometheus-operator --name prometheus-operator --namespace monitoring
helm install coreos/kube-prometheus --name kube-prometheus --namespace monitoring
```

完成之后可以通过如下命令查看服务运行状况：

```bash
$ kubectl get service -n monitoring

NAME                                  TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)             AGE
alertmanager-operated                 ClusterIP   None           <none>        9093/TCP,6783/TCP   2d
kube-prometheus                       ClusterIP   10.43.214.80   <none>        9090/TCP            2d
kube-prometheus-alertmanager          ClusterIP   10.43.177.76   <none>        9093/TCP            2d
kube-prometheus-exporter-kube-state   ClusterIP   10.43.191.75   <none>        80/TCP              2d
kube-prometheus-exporter-node         ClusterIP   10.43.94.42    <none>        9100/TCP            2d
kube-prometheus-grafana               ClusterIP   10.43.19.253   <none>        80/TCP              2d
prometheus-operated                   ClusterIP   None           <none>        9090/TCP            2d
```

# 建立ingress来访问grafana

```yaml
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: prometheus
  namespace: monitoring
spec:
  rules:
  - host: prometheus.monitoring.xxx.xxx.xxx.xip.io
    http:
      paths:
      - backend:
          serviceName: kube-prometheus-grafana
          servicePort: 80
```

完成之后，就可以通过 http://prometheus.monitoring.xxx.xxx.xxx.xip.io 来查看 kubernetes 集群信息了

# Grafana的使用

Grafana默认的管理员账号密码为：admin/admin，登录之后请修改密码。

## 集群信息查看

系统默认建立了一些看板用于查看集群状况：

* Deployment
* Kubernetes Capacity Planning (集群负载状况)
* Kubernetes Cluster Health （集群健康状况）
* ……

## 查看服务状况

默认的看板虽然提供查看Deployment、Pods的状况，但是当我们需要了解特定服务的整体情况时，默认看板不是很方便，这时可以建立通用看板，将需要的数据放到看板中。

点击 "+" --> "Create" --> "Dashboard"，创建一个新的看板，然后在 topmenu 上点击 "Add panel" --> "Graph" --> "Metrics"

在A中输入下面的语句：

    avg by(pod_name) (container_memory_usage_bytes{pod_name=~"service_a.*", container_name!="POD"})

此时可以显示 service_a 的所有 pods 的内存使用状况。

为了让看板变得通用，我们可以添加服务名称变量：settings -> variables --> new

Name输入service_name, Query输入

    label_values(kube_deployment_metadata_generation{namespace="default"}, deployment)

然后将A的语句调整为

        avg by(pod_name) (container_memory_usage_bytes{pod_name=~"$service_name.*", container_name!="POD"})

然后就可以通过选择看板的 service 下拉选单来查看不同 service 的内存状况了。

## 权限

Grafana提供folder和dashboard两个级别的权限，默认是允许匿名访问的，即所有人都可以访问看板信息。如果 kubernetes 有不同的 team 需要查看不同的 service信息，则需要区分权限。

比较好的做法是通过folder来区分权限。

### 屏蔽 kubernetes 集群信息的看板

默认的看板所在的folder是无法更改权限的，可以新建一个folder，然后将默认的看板全部移动到该folder下，然后再设定该folder的权限为不允许匿名访问。

# 参考

* [prometheus-operator](https://github.com/coreos/prometheus-operator/tree/master/helm)
* [Grafana](http://docs.grafana.org/reference/templating/#variables)
