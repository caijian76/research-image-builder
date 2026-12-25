# research-image-builder

科研平台自定义镜像构建器镜像，内置两个工具：

- `crane`：来自 [`github.com/google/go-containerregistry`](https://github.com/google/go-containerregistry)，用于检查与追加镜像层。
- `rpimage-export`：将 OverlayFS upper 目录导出为带白化（whiteout）与 xattr 信息的压缩层 `tar.gz`。

## 镜像

```text
ghcr.io/caijian76/research-image-builder:<version>
```

镜像仅构建 `linux/amd64`，由 `.github/workflows/release-image.yml` 在打 tag 或发布 Release 时推送。

## 构建

```bash
docker build -f Containerfile -t research-image-builder:dev .
```

## rpimage-export

```bash
rpimage-export --upper /source-pvc/upper --output /work/layer.tar.gz
```

成功时向 stdout 输出一行 `RESULT {...}` 统计 JSON，包含文件数、目录数、硬链接、白化数与压缩后大小。

导出时会跳过 `tmp`、`run`、`dev`、`proc`、`sys`、`var/tmp`、`var/log`、`var/cache`、`root/.ssh`、`root/.cache`、`lost+found` 以及主机相关的 `etc/hostname`、`etc/hosts`、`etc/resolv.conf`、SSH host key 与 shell history。

## 运行契约

构建 Job 以如下环境变量调用（`DOCKER_CONFIG` 指向挂载的仓库凭证目录）：

```text
UPPER          OverlayFS upper 目录
BASE           基础镜像引用
TARGET         目标镜像引用
DOCKER_CONFIG  仓库认证配置目录
```

典型流程：

```bash
rpimage-export --upper "$UPPER" --output /work/layer.tar.gz
crane append -b "$BASE" -f /work/layer.tar.gz -t "$TARGET"
```
