# MySQL 5.7 XtraBackup 备份与恢复指南

> **适用环境**
>
> - MySQL：5.7
> - Percona XtraBackup：2.4.28
> - 运行方式：Docker
> - 备份目录：`/data/mysql-backup-test`

> [!IMPORTANT]
> 请将示例中的 `<MYSQL_ROOT_PASSWORD>` 替换为实际密码。不要在公开文档、脚本或代码仓库中保存明文密码。

---

## 1. XtraBackup 镜像制作

### 1.1 创建 Dockerfile

```dockerfile
FROM debian:buster

RUN sed -i 's|deb.debian.org/debian|archive.debian.org/debian|g' /etc/apt/sources.list \
    && sed -i 's|security.debian.org/debian-security|archive.debian.org/debian-security|g' /etc/apt/sources.list \
    && apt-get -o Acquire::Check-Valid-Until=false update \
    && apt-get install -y --no-install-recommends \
        wget \
        curl \
        libaio1 \
        libev4 \
        libgcrypt20 \
        libcurl4 \
        libdbd-mysql-perl \
        libnuma1 \
        rsync \
        gnupg2 \
        lsb-release \
        ca-certificates \
    && rm -rf /var/lib/apt/lists/*

RUN wget -O /tmp/percona-xtrabackup.deb \
        https://downloads.percona.com/downloads/Percona-XtraBackup-2.4/Percona-XtraBackup-2.4.28/binary/debian/buster/x86_64/percona-xtrabackup-24_2.4.28-1.buster_amd64.deb \
    && apt-get update \
    && apt-get install -y /tmp/percona-xtrabackup.deb \
    && rm -f /tmp/percona-xtrabackup.deb \
    && rm -rf /var/lib/apt/lists/*

RUN wget -O /tmp/percona-release.deb \
        https://repo.percona.com/apt/percona-release_latest.generic_all.deb \
    && dpkg -i /tmp/percona-release.deb \
    && percona-release enable-only tools release \
    && apt-get -o Acquire::Check-Valid-Until=false update \
    && apt-get install -y --no-install-recommends qpress \
    && rm -f /tmp/percona-release.deb \
    && rm -rf /var/lib/apt/lists/*

CMD ["bash"]
```

### 1.2 构建镜像

在 Dockerfile 所在目录执行：

```bash
docker build -t xtrabackup-24:2.4.28 .
```

### 1.3 启动临时容器

```bash
docker run --rm -it \
  -v /data/mysql-backup-test:/backup \
  xtrabackup-24:2.4.28 \
  /bin/bash
```

---

## 2. 数据备份

### 2.1 执行全量备份

使用 XtraBackup 容器连接正在运行的 MySQL 5.7 容器，并将备份文件写入宿主机目录。

```bash
docker run --rm \
  --name xtrabackup-job \
  --network container:mysql57 \
  -v /data/mysql57/data:/var/lib/mysql:ro \
  -v /data/mysql-backup-test:/backup \
  xtrabackup-24:2.4.28 \
  innobackupex \
    --user=root \
    --password='<MYSQL_ROOT_PASSWORD>' \
    --host=127.0.0.1 \
    --port=3306 \
    --datadir=/var/lib/mysql \
    --compress \
    --compress-threads=4 \
    --parallel=4 \
    --no-timestamp \
    /backup
```

### 2.2 打包备份目录

```bash
tar -czf mysql-backup.tar.gz /data/mysql-backup-test
```

---

## 3. 数据恢复

### 3.1 解压备份包

```bash
tar -xzf mysql-backup.tar.gz
```

### 3.2 进入 XtraBackup 容器

将宿主机备份目录挂载到容器内的 `/backup`：

```bash
docker run --rm -it \
  -v /data/mysql-backup-test:/backup \
  xtrabackup-24:2.4.28 \
  /bin/bash
```

### 3.3 解压 XtraBackup 压缩文件

在 XtraBackup 容器内执行：

```bash
innobackupex \
  --decompress \
  --remove-original \
  /backup
```

### 3.4 应用事务日志

针对 MySQL 5.7，在 XtraBackup 容器内执行：

```bash
innobackupex \
  --defaults-file=/backup/backup-my.cnf \
  --apply-log \
  /backup
```

### 3.5 将备份数据同步到 MySQL 数据目录

> [!WARNING]
> 以下命令会删除现有 MySQL 数据目录。执行前请确认原数据已妥善备份，并确保 MySQL 容器已经停止。

```bash
rm -rf /data/mysql57/data
mkdir -p /data/mysql57/data
rsync -av /data/mysql-backup-test/ /data/mysql57/data/
```

### 3.6 启动 MySQL 5.7

```bash
docker run -d \
  --name mysql57 \
  --restart unless-stopped \
  -p 3306:3306 \
  -e TZ=Asia/Shanghai \
  -v /data/mysql57/data:/var/lib/mysql \
  mysql:5.7
```

### 3.7 校验恢复结果

查看容器运行状态和启动日志：

```bash
docker ps --filter name=mysql57
docker logs --tail 100 mysql57
```

进入 MySQL 后，可进一步检查数据库和表是否完整：

```bash
docker exec -it mysql57 mysql \
  -uroot \
  -p
```

---

## 4. 常用路径与参数

| 项目 | 路径或值 |
|---|---|
| MySQL 数据目录 | `/data/mysql57/data` |
| 宿主机备份目录 | `/data/mysql-backup-test` |
| 容器内备份目录 | `/backup` |
| XtraBackup 镜像 | `xtrabackup-24:2.4.28` |
| MySQL 镜像 | `mysql:5.7` |
| MySQL 容器名称 | `mysql57` |
