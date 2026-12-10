# 在 {{k8s}} 集群中使用 Cilium 作为 CNI

## 资源

- 官网：<https://cilium.io/>
- GitHub: <https://github.com/cilium>
- `cilium` CLI: <https://github.com/cilium/cilium-cli>
- `hubble` CLI: <https://github.com/cilium/hubble>

## 安装

为方便先在工作终端上安装 `cilium` 和 `hubble` CLI 工具。

Cilium 节点要求 Linux 内核 5.10 以上，支持 eBPF.

Cilium 可完全代替 `kube-proxy`, 因此安装 {{k8s}} 集群时可以省略 `kube-proxy`:

```console
$ sudo kubeadm init --skip-phases=addon/kube-proxy --config kubeadm_init.yaml
```

配置中不需要指定 podCIDR. Pod 的 IP 池由 Cilium 分配。

可以用 `cilium` 向当前 {{k8s}} 集群发起安装，实质上仍然是拉取 helm chart 进行安装。

直接用 Helm 安装。首先下载 chart:

```console
$ helm repo add cilium https://helm.cilium.io/
"cilium" has been added to your repositories
$ helm repo update
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "cilium" chart repository
Update Complete. ⎈Happy Helming!⎈
$ helm pull cilium/cilium
```

安装：

```console
$ helm install cilium cilium-1.20.4.tgz -n kube-system \
  --set kubeProxyReplacement=true \
  --set hubble.enabled=true \
  --set hubble.relay.enabled=true \
  --set hubble.ui.enabled=true \
  --set k8sServiceHost=10.225.4.51 \
  --set k8sServicePort=6443 \
  --set ipam.mode=cluster-pool \
  --set ipam.operator.clusterPoolIPv4PodCIDRList='{192.168.0.0/16}' \
  --set ipam.operator.clusterPoolIPv4MaskSize=24
NAME: cilium
LAST DEPLOYED: Wed Nov 11 15:38:28 2026
NAMESPACE: kube-system
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
You have successfully installed Cilium with Hubble Relay and Hubble UI.

WARNINGS:
- WARNING: TLS is not enabled for the Hubble Relay server (hubble.relay.tls.server.enabled=false).
  This means Hubble Relay communications may not be encrypted. For more information about the security
  implications and suggested controls, please see: https://docs.cilium.io/en/stable/security/threat-model/#hubble-data-attacker

Your release version is 1.20.4.

For any further help, visit https://docs.cilium.io/en/v1.20/gettinghelp
```

> [!NOTE]
>
> - 因为没有 `kube-proxy`, 内部服务不能用，需要用参数 `k8sServiceHost`, `k8sServicePort` 显式指定 API service.
> - Cilium 默认的 IPAM 模式是 `cluster-pool`, 最好显式指定 `podCIDR` 以免跟 `serviceCIDR` 碰撞。

安装成功后，查看状态：

```console
$ cilium status
    /¯¯\
 /¯¯\__/¯¯\    Cilium:             OK
 \__/¯¯\__/    Operator:           OK
 /¯¯\__/¯¯\    Envoy DaemonSet:    OK
 \__/¯¯\__/    Hubble Relay:       OK
    \__/       ClusterMesh:        disabled
...
```

安装的工作负载：

```console
$ kubectl get svc,deploy,ds -n kube-system
NAME                   TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                  AGE
service/cilium-envoy   ClusterIP   None            <none>        9964/TCP                 14m
service/hubble-peer    ClusterIP   10.98.245.242   <none>        443/TCP                  14m
service/hubble-relay   ClusterIP   10.106.53.216   <none>        80/TCP                   14m
service/hubble-ui      ClusterIP   10.104.98.14    <none>        80/TCP                   14m
service/kube-dns       ClusterIP   10.96.0.10      <none>        53/UDP,53/TCP,9153/TCP   4h42m

NAME                              READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/cilium-operator   2/2     2            2           14m
deployment.apps/coredns           2/2     2            2           4h42m
deployment.apps/hubble-relay      1/1     1            1           14m
deployment.apps/hubble-ui         1/1     1            1           14m

NAME                          DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR            AGE
daemonset.apps/cilium         3         3         3       3            3           kubernetes.io/os=linux   14m
daemonset.apps/cilium-envoy   3         3         3       3            3           kubernetes.io/os=linux   14m
```

对应每个节点，创建了一个 CiliumNode 对象：

```console
$ kubectl get cn
NAME   CILIUMINTERNALIP   INTERNALIP    AGE
las0   192.168.1.116      10.225.4.51   29m
las1   192.168.0.189      10.225.4.52   29m
las2   192.168.2.47       10.225.4.53   29m
```

对应每个被管理的 Pod, 在相应的命名空间创建了一个 CiliumEndpoint 对象：

```console
$ kubectl get cep -n kube-system
NAME                            SECURITY IDENTITY   ENDPOINT STATE   IPV4            IPV6
coredns-6b5f954497-8jjw5        28179               ready            192.168.1.75    
coredns-6b5f954497-lhbrj        28179               ready            192.168.1.17    
hubble-relay-7b9cc7bdd5-bf4p9   22419               ready            192.168.0.25    
hubble-ui-865d8bd5cf-ppqjm      11798               ready            192.168.0.161
```

## 网络连接分析

从 Pod 内观察：

```console
$ kubectl exec xwing -- ip -br link
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP> 
tunl0@NONE       DOWN           0.0.0.0 <NOARP> 
eth0@if13        UP             a2:f0:2c:08:4a:df <BROADCAST,MULTICAST,UP,LOWER_UP>
$ kubectl exec xwing -- ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128 
tunl0@NONE       DOWN           
eth0@if13        UP             192.168.2.72/32 fe80::a0f0:2cff:fe08:4adf/64 
$ kubectl exec xwing -- ip route
default via 192.168.2.47 dev eth0 mtu 1450
192.168.2.47 dev eth0 scope link
```

从主机观察：

```console
$ ip -d link show | grep -A2 '^13:'
13: lxc5573691a7519@if12: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether 52:9a:0e:28:15:14 brd ff:ff:ff:ff:ff:ff link-netns cni-380f048c-0d6e-f129-053c-d0f34973733d promiscuity 0 minmtu 68 maxmtu 65535 
    veth addrgenmode eui64 numtxqueues 16 numrxqueues 16 gso_max_size 65536 gso_max_segs 65535
$ sudo ip -n cni-380f048c-0d6e-f129-053c-d0f34973733d -br link
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
tunl0@NONE       DOWN           0.0.0.0 <NOARP>
eth0@if13        UP             a2:f0:2c:08:4a:df <BROADCAST,MULTICAST,UP,LOWER_UP>
```

安装的 BPF:

```console
$ sudo bpftool net show dev lxc5573691a7519
xdp:

tc:
lxc5573691a7519(13) clsact/ingress cil_from_container-lxc5573691a7519 id 1066

flow_dissector:

```

主机网络：

```console
$ ip -br link show cilium_host
cilium_host@cilium_net UP             ae:40:6f:1a:cc:7e <BROADCAST,MULTICAST,NOARP,UP,LOWER_UP> 
$ ip -br link show cilium_net
cilium_net@cilium_host UP             8a:a1:d0:49:04:f0 <BROADCAST,MULTICAST,NOARP,UP,LOWER_UP> 
$ ip -br a show cilium_host
cilium_host@cilium_net UP             192.168.2.47/32 fe80::ac40:6fff:fe1a:cc7e/64 
$ ip -br a show cilium_net
cilium_net@cilium_host UP             fe80::88a1:d0ff:fe49:4f0/64 
```

`cilium_host` 的 IP 就是 CiliumNode 的内部 IP. 安装的 eBPF:

```console
$ sudo bpftool net show dev cilium_host
xdp:

tc:
cilium_host(6) clsact/ingress cil_to_host-cilium_host id 1036
cilium_host(6) clsact/egress cil_from_host-cilium_host id 1061

flow_dissector:

$ sudo bpftool net show dev cilium_net
xdp:

tc:
cilium_net(5) clsact/ingress cil_to_host-cilium_net id 1101

flow_dissector:

```

主机到 Pod 路由：

```console
$ ip route list root 192.168.0.0/16
192.168.0.0/24 via 192.168.2.47 dev cilium_host proto kernel src 192.168.2.47 mtu 1450 
192.168.1.0/24 via 192.168.2.47 dev cilium_host proto kernel src 192.168.2.47 mtu 1450 
192.168.2.0/24 via 192.168.2.47 dev cilium_host proto kernel src 192.168.2.47 
192.168.2.47 dev cilium_host proto kernel scope link
```

VXLAN 接口：

```console
$ ip -d link show cilium_vxlan
7: cilium_vxlan: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/ether d2:52:02:04:00:e9 brd ff:ff:ff:ff:ff:ff promiscuity 0 minmtu 68 maxmtu 65535 
    vxlan external id 0 srcport 0 0 dstport 8472 nolearning ttl auto ageing 300 udpcsum noudp6zerocsumtx noudp6zerocsumrx addrgenmode eui64 numtxqueues 1 numrxqueues 1 gso_max_size 65536 gso_max_segs 65535
$ ip -br a show cilium_vxlan
cilium_vxlan     UNKNOWN        fe80::d052:2ff:fe04:e9/64 
$ sudo bpftool net show dev cilium_vxlan
xdp:

tc:
cilium_vxlan(7) clsact/ingress cil_from_overlay-cilium_vxlan id 1027
cilium_vxlan(7) clsact/egress cil_to_overlay-cilium_vxlan id 1030

flow_dissector:

```

主机网卡安装的 BPF:

```console
$ sudo bpftool net show dev ens3
xdp:

tc:
ens3(2) clsact/ingress cil_from_netdev-ens3 id 1106
ens3(2) clsact/egress cil_to_netdev-ens3 id 1111

flow_dissector:

```

## NetworkPolicy

```console
$ kubectl get all
NAME                             READY   STATUS    RESTARTS      AGE
pod/deathstar-865489c5d5-jn67s   1/1     Running   1 (64m ago)   6h59m
pod/deathstar-865489c5d5-twrwk   1/1     Running   0             6h59m
pod/tiefighter                   1/1     Running   0             6h59m
pod/xwing                        1/1     Running   0             6h59m

NAME                 TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
service/deathstar    ClusterIP   10.107.155.244   <none>        80/TCP    6h59m
service/kubernetes   ClusterIP   10.96.0.1        <none>        443/TCP   30h

NAME                        READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/deathstar   2/2     2            2           6h59m

NAME                                   DESIRED   CURRENT   READY   AGE
replicaset.apps/deathstar-865489c5d5   2         2         2       6h59m
```

```console
$ kubectl exec xwing -- curl -s -XPOST deathstar.default.svc.cluster.local/v1/request-landing
Ship landed
$ kubectl exec tiefighter -- curl -s -XPOST deathstar.default.svc.cluster.local/v1/request-landing
Ship landed
```

### L3/L4 Policy

:::{literalinclude} /_files/macos/workspace/k8s/empire_cnp.yaml
:::

```console
$ kubectl apply -f empire_cnp.yaml
ciliumnetworkpolicy.cilium.io/rule1 created
```

作为对比，如果 CNI 用的是 Calico, 相同功能的 NetworkPolicy:

:::{literalinclude} /_files/macos/workspace/k8s/empire_calico_cnp.yaml
:::

```console
$ kubectl apply -f empire_calico_cnp.yaml 
networkpolicy.projectcalico.org/rule1 created
```

使用 {{k8s}} 原生的 NetworkPolicy:

:::{literalinclude} /_files/macos/workspace/k8s/empire_k8s_cnp.yaml
:::

```console
$ kubectl apply -f empire_k8s_cnp.yaml 
networkpolicy.networking.k8s.io/rule1 created
```

### L7 Policy

```console
$ kubectl exec tiefighter -- curl -s -XPUT deathstar.default.svc.cluster.local/v1/exhaust-port
Panic: deathstar exploded
...
```

:::{literalinclude} /_files/macos/workspace/k8s/empire_l7_cnp.yaml
:diff: /_files/macos/workspace/k8s/empire_cnp.yaml
:::

## Hubble

```console
$ hubble status -P
Healthcheck (via 127.0.0.1:4245): Ok
Current/Max Flows: 12,285/12,285 (100.00%)
Flows/s: 11.47
Connected Nodes: 3/3
```

> [!TIP]
> 在本机另一个终端进行端口转发就不用每次加 `-P` 了：
>
> ```console
> $ cilium hubble port-forward
> ℹ️  Hubble Relay is available at 127.0.0.1:4245
> ```

```console
$ hubble list nodes -P
NAME   STATUS      AGE         FLOWS/S   CURRENT/MAX-FLOWS
las0   Connected   25h10m18s   4.55      4095/4095 (100.00%)
las1   Connected   25h10m18s   4.74      4095/4095 (100.00%)
las2   Connected   25h10m17s   1.95      4095/4095 (100.00%)
```

```console
$ hubble observe --to-service kube-system/kube-dns -f -P
```

## Hubble UI

```console
$ cilium hubble ui
```

## cilium-dbg

看状态、参数：

```console
$ kubectl exec -n kube-system cilium-bkrlv -- cilium-dbg status
```

看端点（可以看到绑定的 Policy）：

```console
$ kubectl exec -n kube-system cilium-bkrlv -- cilium-dbg endpoint list
```

看 Policy:

```console
$ kubectl exec -n kube-system cilium-bkrlv -- cilium-dbg policy get
```

看 IP:

```console
$ kubectl exec -n kube-system cilium-bkrlv -- cilium-dbg ip list
```

看 IP 缓存：

```console
$ kubectl exec -n kube-system cilium-bkrlv -- cilium-dbg bpf ipcache list
```

看 Service 的 backends:

```console
$ kubectl exec -n kube-system cilium-bkrlv -- cilium-dbg bpf lb list
```

看 conntrack:

```console
$ kubectl exec -n kube-system cilium-bkrlv -- cilium-dbg bpf ct list
```

监控流量：

```console
$ kubectl exec -n kube-system cilium-bkrlv -- cilium-dbg monitor --from 307
```

## 在 Kamaji 租户集群中安装 Cilium

TenantControlPlane 的 `spec.networkProfile.podCidrs` 以及 `spec.addons.kubeProxy` 去掉。加入节点，然后安装：

```console
$ helm install cilium cilium-1.20.4.tgz --kubeconfig=user.kubeconfig -n kube-system \
  --set kubeProxyReplacement=true \
  --set hubble.enabled=true \
  --set hubble.relay.enabled=true \
  --set hubble.ui.enabled=true \
  --set k8sServiceHost=10.225.4.51 \
  --set k8sServicePort=30443 \
  --set ipam.mode=cluster-pool \
  --set ipam.operator.clusterPoolIPv4PodCIDRList='{192.168.0.0/16}' \
  --set ipam.operator.clusterPoolIPv4MaskSize=24 \
  --set operator.replicas=1
```

```console
$ cilium status --kubeconfig=user.kubeconfig
```

```console
$ hubble status -P --kubeconfig=user.kubeconfig
```
