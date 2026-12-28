---
title: "生产环境敏感字段脱敏实战：覆盖 5 个 Tomcat 实例的 JAR 包替换"
published: 2026-12-27
description: "安全巡检发现后台页面明文展示用户手机号。本文记录通过替换 5 个 Tomcat 实例中的业务 JAR 包、在服务端完成敏感字段脱敏的全过程：备份、替换、MD5 校验、逐节点重启，以及回滚预案与多实例变更经验。"
image: ./images/bg022.png
tags: [安全, 数据脱敏, Tomcat, 漏洞修复, 运维]
category: 技术
draft: false
---

> **摘要**：安全巡检发现后台系统多个页面直接明文展示用户手机号等敏感信息。本文记录通过替换业务 JAR 包完成数据脱敏的全过程——覆盖 5 个 Tomcat 实例的备份、替换、MD5 校验与逐节点重启，以及多实例生产环境变更的通用经验。
>
> 文中出现的实例名、路径、文件名与哈希值均已使用替代值做脱敏处理，操作流程与思路保持原样。

---

## 一、问题：明文的手机号，就挂在页面上

日常安全巡检发现，后台管理系统部分页面直接展示了用户的手机号等敏感信息，未做任何脱敏。对于有登录态的内部用户来说，这意味着一次批量浏览就能带走成百上千条 PII（个人身份信息），属于典型的数据泄露风险点。

**修复思路**：服务端出数据时就脱敏，而不是依赖前端打码。具体做法是将 Tomcat 应用中的 `acme-addressbook-3.1.0.jar` 替换为已内置脱敏逻辑的新版本，敏感字段（如手机号）在接口返回前即被掩码处理（如 `138****5678`）。

> [!TIP]
> 为什么不在前端打码？接口响应里依然是明文，抓包或直接调用接口就能拿到原始数据。只在前端隐藏等于没做，脱敏必须发生在数据离开服务端之前。

**涉及的服务实例**（共 5 个，均使用同一个 JAR）：

| 实例名称 | 角色 | 应用目录 |
|---|---|---|
| `tomcat-admin-01` | 管理后台服务 | `webapps/acmeAdmin` |
| `tomcat-portal-01` | 门户服务节点 1 | `webapps/acme` |
| `tomcat-portal-02` | 门户服务节点 2 | `webapps/acme` |
| `tomcat-portal-03` | 门户服务节点 3 | `webapps/acme` |
| `tomcat-schedule-01` | 定时任务调度服务 | `webapps/acmeAdmin` |

5 个实例共用同一个 JAR，漏替换任何一个都会出现"部分页面脱敏、部分页面明文"的尴尬局面——所以这次变更的关键不是单点操作，而是**清单管理**。

---

## 二、动手前的三件事

1. **新版 JAR 包就位**：已上传至 `/opt/release/20261226/`，替换前先记录它的 MD5 作为基准值。
2. **变更窗口已申请**：JAR 只有在 JVM 重新加载后才会生效，必须重启进程，因此安排在业务低峰期（本次为周六）。
3. **回退方案明确**：所有实例替换前都要备份原包，备份文件名带日期，回滚命令保证可以直接复制执行。

---

## 三、操作流程：备份 → 替换 → 校验 → 重启

### 3.1 单实例标准动作（以 Admin 服务为例）

所有实例的操作都是同一套动作，先把标准流程走通：

```bash
# ① 定位目标 JAR
cd /srv/acme/service/tomcat-admin-01/webapps/acmeAdmin/WEB-INF/lib
ls -l acme-addressbook-3.1.0.jar

# ② 备份：cp -rp 保留权限、属主与时间戳，日期后缀便于追溯
cp -rp ./acme-addressbook-3.1.0.jar ./acme-addressbook-3.1.0.jar_bak20261226

# ③ 用新版本替换
cp -rp /opt/release/20261226/acme-addressbook-3.1.0.jar ./acme-addressbook-3.1.0.jar
ls -l acme-addressbook-3.1.0.jar*

# ④ MD5 校验：两行输出必须一致
md5sum /opt/release/20261226/acme-addressbook-3.1.0.jar \
       ./acme-addressbook-3.1.0.jar

# ⑤ 重启生效
ps -ef | grep [t]omcat-admin-01          # 查出进程号
kill <进程号>
# 等待进程完全退出（ps -p <进程号> 无输出）后，回到实例根目录启动
cd /srv/acme/service/tomcat-admin-01
./bin/startup.sh
```

> [!WARNING]
> 覆盖 JAR 后如果不重启，Tomcat 仍在使用旧类，脱敏不会生效；`kill` 之后要确认进程真正退出再执行 `startup.sh`，否则可能出现端口占用，或者两个进程抢同一份日志。

### 3.2 三个 Portal 节点：同一段操作 × 3

portal-01 / portal-02 / portal-03 的操作完全一致，只有路径中的实例编号不同。手动执行三遍也可以，但更推荐用一段小循环，避免复制粘贴时改错路径：

```bash
for n in 01 02 03; do
  cd /srv/acme/service/tomcat-portal-$n/webapps/acme/WEB-INF/lib || exit 1

  # mv 重命名 = 备份 + 移除原文件，一步到位
  mv ./acme-addressbook-3.1.0.jar ./acme-addressbook-3.1.0.jar_bak20261226

  # 拷入新包
  cp -rp /opt/release/20261226/acme-addressbook-3.1.0.jar .
done
```

> [!NOTE]
> `cd ... || exit 1` 很重要：如果某个实例的路径不存在（比如实例编号写错），脚本会立刻停下，而不是把新包拷到错误的当前目录里。

三个节点替换完成后先不急着重启，等 Schedule 也替换完，再统一做一次批量校验。

### 3.3 Schedule 服务

```bash
cd /srv/acme/service/tomcat-schedule-01/webapps/acmeAdmin/WEB-INF/lib
ls -l acme-addressbook-3.1.0*

# 同样是先备份、再替换
mv ./acme-addressbook-3.1.0.jar ./acme-addressbook-3.1.0.jar_bak20261226
cp -rp /opt/release/20261226/acme-addressbook-3.1.0.jar .
```

### 3.4 全量校验：一条命令核对 5 个实例

5 个实例全部替换完成后，把所有目标路径写进一条 `md5sum` 命令，一次性核对：

```bash
md5sum /opt/release/20261226/acme-addressbook-3.1.0.jar \
       /srv/acme/service/tomcat-admin-01/webapps/acmeAdmin/WEB-INF/lib/acme-addressbook-3.1.0.jar \
       /srv/acme/service/tomcat-portal-01/webapps/acme/WEB-INF/lib/acme-addressbook-3.1.0.jar \
       /srv/acme/service/tomcat-portal-02/webapps/acme/WEB-INF/lib/acme-addressbook-3.1.0.jar \
       /srv/acme/service/tomcat-portal-03/webapps/acme/WEB-INF/lib/acme-addressbook-3.1.0.jar \
       /srv/acme/service/tomcat-schedule-01/webapps/acmeAdmin/WEB-INF/lib/acme-addressbook-3.1.0.jar
```

六行输出的哈希完全一致，才算替换到位；任何一行不一致，先停下来排查，不要进入重启环节。

### 3.5 逐节点重启与验证

重启顺序：**admin → portal-01 → portal-02 → portal-03 → schedule**。每重启一个节点，确认启动成功后再处理下一个，以 portal-01 为例：

```bash
cd /srv/acme/service/tomcat-portal-01
ps -ef | grep [t]omcat-portal-01
kill <进程号>
# 等待进程完全退出后
./bin/startup.sh

# 观察启动日志，看到 "Server startup in xxx ms" 即启动完成
tail -n 100 logs/catalina.out
```

> [!TIP]
> **为什么逐个重启而不是同时重启？** 保证任意时刻至少有部分节点可用；即使新 JAR 有问题，也只影响一个节点，可以立即回滚该节点观察，而不是整个集群一起不可用。

每个节点启动后，除了看日志，还要在页面上实测：用测试账号打开原来明文展示手机号的页面，确认已经变成 `138****5678` 这样的掩码格式。日志只证明进程起来了，脱敏是否真正生效要在页面上亲眼确认。

重启完成后，顺手确认周边实例没有被误伤：

```bash
ps -ef | grep [t]omcat-open-01
ps -ef | grep [t]omcat-schedule-01
```

> [!NOTE]
> `ps -ef | grep [t]omcat` 中的 `[t]` 是一个小技巧：正则 `[t]omcat` 能匹配到 `tomcat` 进程，却不会匹配到 `grep [t]omcat` 这条命令本身，省去再 `grep -v grep` 的麻烦。

### 3.6 回滚：出问题时分钟级恢复

单个节点验证异常时，用备份包覆盖回去并重启该节点即可：

```bash
cd /srv/acme/service/tomcat-portal-01/webapps/acme/WEB-INF/lib
cp -rp acme-addressbook-3.1.0.jar_bak20261226 acme-addressbook-3.1.0.jar
md5sum acme-addressbook-3.1.0.jar          # 与替换前的基准值核对

cd /srv/acme/service/tomcat-portal-01
ps -ef | grep [t]omcat-portal-01
kill <进程号>
# 等待进程完全退出后
./bin/startup.sh
```

备份文件一直在原目录，回滚不需要再找包、传包，这也是"备份必须带日期后缀、必须留在原位"的原因。

---

## 四、复盘：多实例 JAR 变更的 checklist

| 环节 | 动作 | 目的 |
|---|---|---|
| 备份 | `cp -rp` / `mv` + 日期后缀 | 保留回退能力 |
| 替换 | `cp -rp` 从发布目录拷贝新包 | 部署新版 JAR |
| 校验 | 一条 `md5sum` 把源包与 5 个目标逐一比对 | 确保文件完整、版本正确、没有漏网实例 |
| 重启 | `kill` + `startup.sh`，逐节点执行 | 使新 JAR 生效且不放大故障 |
| 验证 | `tail` 启动日志 + 页面实测 | 确认服务正常、脱敏生效 |
| 回滚 | 备份包覆盖回原位并重启 | 异常时分钟级恢复 |

几条踩坑换来的经验：

1. **先备份，再替换，永远如此**。生产环境的回退能力是保命手段，不是可选项。
2. **MD5 必做**。文件拷贝可能因磁盘、网络原因损坏，这是成本最低的完整性保障；批量场景把所有目标路径写进一条 `md5sum` 命令，一次看完。
3. **`cp -rp` 而不是裸 `cp`**。保留文件属主和权限，避免因权限错乱导致应用加载 JAR 失败。
4. **备份命名带日期**（`_bak20261226`）。多个历史版本共存时，一眼就能知道该回滚到哪一版。
5. **重启后要看日志，更要看页面**。日志只证明进程起来了，"手机号是否真的变成 `138****`"要在页面上亲眼确认。
6. **用循环和清单对抗遗漏**。5 个实例、6 个路径，靠人眼逐条核对迟早会出错；循环执行、一条命令校验，才能保证"一个都不少"。

---

## 五、写在最后：比"换包"更重要的功课

这次整改操作本身不难——本质上就是"换文件 + 重启"。但当同一个 JAR 分布在 5 个实例上时，真正的风险点从"操作对不对"变成了"**有没有漏、坏了能不能退**"。清单化操作、逐节点灰度、哈希校验、带日期备份，这四个习惯值得沉淀到所有类似的变更中。

更进一步，如果这类替换频繁发生，建议：

- **自动化**：用 Ansible 或脚本批量执行同样的"备份→替换→校验→重启"流程，消除人工遗漏；
- **制品管理**：JAR 包统一走 Nexus / Artifactory 版本管理，告别手工拷贝传递制品；
- **监控告警**：重启后配置健康检查，服务异常第一时间感知，而不是等用户报障。

脱敏只是数据安全的起点——JAR 能被替换，也可能被回退。把制品管理和变更审计跟上来，才能让"修好"变成"一直好"。
