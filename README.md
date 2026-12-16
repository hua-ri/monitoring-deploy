# monitoring-deploy

使用 Helmfile 在 Kubernetes 的 `monitoring` Namespace 部署独立 Prometheus Server，包含本地持久化存储、Kubernetes 基础指标采集和 NGINX HTTPS 入口。

当前 values 面向 `pops-dev` 测试集群。其他集群使用前需调整域名、IngressClass、StorageClass、镜像源和资源规格。

## 版本与资源

| 项目 | 配置 |
|---|---|
| Prometheus Chart | 27.52.0 |
| Prometheus | v3.8.1 |
| 工作负载 | 单副本 StatefulSet |
| 本地存储 | 50 GiB |
| 本地保留 | 15 天，TSDB Block 上限 40 GB |
| 访问域名 | `prometheus.pops-dev.diezhi.net` |

本次未安装 Thanos、Grafana、Alertmanager、Pushgateway、Node Exporter 或 Kube State Metrics。

## 目录

```text
monitoring-deploy/
├── helmfile.yaml.gotmpl
├── environments/test/
│   └── prometheus-values.yaml
└── vendor/
    └── prometheus-27.52.0.tgz
```

## 部署

先创建 `monitoring` Namespace 和 `prometheus-tls` Secret。TLS Secret 需要包含 `tls.crt`、`tls.key` 和 `ca.crt`，证书 SAN 必须覆盖访问域名。

```bash
helmfile --kube-context=pops-dev \
  -f helmfile.yaml.gotmpl template

helmfile --kube-context=pops-dev \
  -f helmfile.yaml.gotmpl sync --enable-live-output
```

验证：

```bash
kubectl --context=pops-dev -n monitoring get pods,pvc,ingress

curl --cacert .run/tls/ca.crt \
  --resolve prometheus.pops-dev.diezhi.net:443:10.212.33.43 \
  https://prometheus.pops-dev.diezhi.net/-/ready
```

## 清理

以下操作会永久删除 Prometheus 本地 TSDB，执行前必须确认历史指标已备份：

```bash
helmfile --kube-context=pops-dev \
  -f helmfile.yaml.gotmpl destroy \
  --skip-charts --deleteWait --deleteTimeout 600

kubectl --context=pops-dev delete namespace monitoring \
  --wait=true --timeout=5m
```

删除 Namespace 会删除其中的 PVC。动态 PV 是否删除底层云盘取决于回收策略，清理后必须单独检查。

## 文档

- [部署与验证](https://www.feishu.cn/wiki/QqfZwGGztiOBa8kE1ObcBFnzn9g)
- [清理指南](https://www.feishu.cn/wiki/XLqQwZyZfip5HLkC95QcNFKynne)
- [Thanos 数据存储](https://www.feishu.cn/wiki/AQybwwTnLi2tpNkS0BMcNESonue)
- [业界实践调研与选型建议](https://www.feishu.cn/wiki/L5PTwPLPtiOexUknyEhcfZBOn5w)

## 安全说明

`.run/`、`.idea/` 和本地工具状态文件不会提交。不要提交密码、AccessKey、Token、CA 私钥、TLS 私钥或真实对象存储连接信息。
