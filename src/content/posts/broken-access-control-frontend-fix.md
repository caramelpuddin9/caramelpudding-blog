---
title: "越权漏洞整改实战：Nginx 与 Tomcat 多实例前端包替换"
published: 2026-12-28
description: "记录一次越权（Broken Access Control）漏洞的整改过程：更新接入层 Nginx 与后端 Tomcat 共 8 个部署点的前端包，隐藏表单明细高级筛选中的敏感入口，并复盘备份、校验、替换、重载全流程与后续服务端加固方向。"
image: ./images/bg023.jpg
tags: [安全, 越权漏洞, Nginx, Tomcat, 漏洞修复]
category: 技术
draft: false
---

> **摘要**：本文记录一次越权（Broken Access Control）漏洞的整改全过程：通过更新接入服务器与内网接入机的 Nginx 前端包，以及 Tomcat 上多个应用实例内嵌的前端包，隐藏表单明细数据中高级筛选的"更多条件"入口，阻断攻击者借该入口越权获取用户敏感信息。文末也讨论了为什么前端整改只是止血，以及服务端加固的方向。
>
> 文中所有实例名、路径、文件名与哈希值均已使用替代值做脱敏处理。

---

## 一、背景：什么是越权，这次的问题出在哪

越权漏洞是 OWASP Top 10 中"失效的访问控制（Broken Access Control）"的典型形态，通常分为两类：

- **水平越权**：同权限级别的用户 A 访问到了用户 B 的数据；
- **垂直越权**：低权限用户执行了高权限用户才能执行的操作。

本次漏洞的触发链路是：系统"表单明细数据"页面提供了**高级筛选**功能，其"更多条件"面板里存在一些敏感筛选条件。前端虽然对普通用户隐藏了入口，但该限制**只在前端实现**——攻击者只要构造请求（或直接使用被隐藏的筛选条件），就能绕过界面限制，批量检索、导出本不该看到的用户敏感数据。

这类问题的通病在于：**安全控制只做在了前端，服务端没有做同等强度的鉴权和字段过滤**。本次整改作为快速止血方案，先从前端包层面收敛入口；服务端接口层的鉴权加固则作为长期项，在文末展开。

## 二、整改方案概览

整改目标：隐藏表单明细数据中高级筛选的"更多条件"按钮，阻断越权获取用户敏感信息的入口。

涉及的前端包统称为 `web-ui`（版本包 `web-ui.zip`），需要覆盖以下三类部署点，共 8 处：

| 部署点 | 服务器角色 | 目录位置 |
|---|---|---|
| Nginx 静态资源 | 接入服务器 / 内网接入机 | `/data/nginx/html/acme`、`/data/nginx/html/acmeAdmin`、`/data/nginx/html/schedule` |
| Tomcat 应用 | portal-01 / portal-02 / portal-03 | `webapps/acme/` |
| Tomcat 应用 | schedule-01、open-01 | `webapps/acmeAdmin/` |

整改流程遵循"**备份 → 校验 → 替换 → 重载**"四步法，核心原则是：每一步都可回滚、可校验。

## 三、实施步骤详解

### 3.1 确认运行中的服务

动手前先摸清进程现状，确认 Nginx 和各 Tomcat 实例都在正常运行：

```bash
ps -ef | grep [n]ginx        # 确认 Nginx 主进程与 worker 进程
ps -ef | grep [j]ava         # 确认各 Tomcat 实例对应的 Java 进程
```

### 3.2 Nginx 静态前端包更新（以 acme 站点为例）

以 `/data/nginx/html/acme` 为例走通单个站点的流程（假设 `web-ui.zip` 内顶层目录就是 `web-ui/`）：

```bash
# ① 进入站点目录
cd /data/nginx/html/acme

# ② 上传新包并校验完整性：两行输出的哈希必须一致
cp /opt/release/20261226/web-ui.zip .
md5sum /opt/release/20261226/web-ui.zip ./web-ui.zip
# 3f6c1a9e5b2d47c8e0f4a7b1d9c2e6f8  /opt/release/20261226/web-ui.zip
# 3f6c1a9e5b2d47c8e0f4a7b1d9c2e6f8  ./web-ui.zip

# ③ 先解压到同目录下的临时目录，暂时不动线上目录
rm -rf ./_new && unzip -q web-ui.zip -d ./_new

# ④ 备份旧版本 —— 回滚的命脉，绝不能省
mv web-ui web-ui_bak20261226

# ⑤ 整目录换入新版
mv ./_new/web-ui ./web-ui
rm -rf ./_new
ls -ld web-ui web-ui_bak20261226
```

`acmeAdmin` 和 `schedule` 两个站点目录同样处理，用一段循环避免重复劳动：

```bash
for site in acmeAdmin schedule; do
  cd /data/nginx/html/$site || exit 1
  cp -f /opt/release/20261226/web-ui.zip .
  md5sum /opt/release/20261226/web-ui.zip ./web-ui.zip   # 两行哈希一致再继续
  rm -rf ./_new && unzip -q web-ui.zip -d ./_new
  mv web-ui web-ui_bak20261226
  mv ./_new/web-ui ./web-ui
  rm -rf ./_new
done
```

> [!NOTE]
> 如果 `cp` 时弹出 `overwrite ...?` 提示，通常是 shell 里配置了 `alias cp='cp -i'`。脚本中显式使用 `cp -f`（或 `\cp -f`）即可跳过交互确认，避免批量流程卡在提示符上。

### 3.3 Tomcat 应用内嵌前端包更新

部分前端包是打包在 Tomcat 的 `webapps` 内随应用发布的，需要逐个实例替换。涉及 5 个实例：portal-01 / 02 / 03 的 `webapps/acme`，以及 schedule-01、open-01 的 `webapps/acmeAdmin`。

把实例清单直接写进循环，一行一个部署点：

```bash
while read -r inst app; do
  cd "/srv/acme/service/$inst/webapps/$app" || exit 1
  mv ./web-ui ./web-ui_bak20261226
  cp -rp /opt/release/20261226/web-ui .
  ls -ld ./web-ui ./web-ui_bak20261226
done <<'EOF'
tomcat-portal-01 acme
tomcat-portal-02 acme
tomcat-portal-03 acme
tomcat-schedule-01 acmeAdmin
tomcat-open-01 acmeAdmin
EOF
```

> [!NOTE]
> 这里用的是 `mv` + `cp -rp`，而不是直接覆盖：先把旧目录整体改名保留，再拷入新目录。`-rp` 参数保证权限、属主和目录结构原样保留，避免属主错乱导致静态资源 403。另外，循环里的实例清单本身就充当了"部署点清单"，漏没漏一眼可见；注意重跑前先确认备份目录不存在同名，否则 `mv` 会把新目录移进已有备份里。

### 3.4 批量验证：8 个部署点一个都不能少

替换完成后，对每个部署点的 `web-ui` 目录计算一次聚合哈希（目录内所有文件的哈希再哈希），8 个部署点的输出必须完全一致：

```bash
for dir in \
  /data/nginx/html/acme \
  /data/nginx/html/acmeAdmin \
  /data/nginx/html/schedule \
  /srv/acme/service/tomcat-portal-01/webapps/acme \
  /srv/acme/service/tomcat-portal-02/webapps/acme \
  /srv/acme/service/tomcat-portal-03/webapps/acme \
  /srv/acme/service/tomcat-schedule-01/webapps/acmeAdmin \
  /srv/acme/service/tomcat-open-01/webapps/acmeAdmin; do
  printf '%-58s ' "$dir"
  (cd "$dir" && find web-ui -type f -print0 | sort -z | xargs -0 md5sum | md5sum | cut -d' ' -f1)
done
```

> [!TIP]
> `find` 输出的相对路径在所有部署点上完全相同（都是 `web-ui/...`），所以聚合哈希可以直接横向比较。只要某一个部署点还残留旧文件或漏替换，哈希就会和其他点对不上，比逐个目录 `ls` 可靠得多。

### 3.5 重载 Nginx 使静态资源生效

静态文件替换后，Nginx 一般会立即读到新文件；若开启了 `open_file_cache` 等缓存机制，建议平滑重载，极端情况再 stop / start：

```bash
/data/nginx/sbin/nginx -t              # 先检查配置语法
/data/nginx/sbin/nginx -s reload       # 平滑重载：不中断已有连接

# 如需完全重启（极端情况）：
/data/nginx/sbin/nginx -s stop
/data/nginx/sbin/nginx
```

Tomcat 侧的静态资源通常随应用热加载，无需重启 Tomcat；如果应用或浏览器缓存策略不允许，可安排在变更窗口内逐实例重启验证，并提醒用户强刷（或清理 CDN / 浏览器缓存）后再看页面。

### 3.6 验证整改效果

- 用无痕窗口或强刷（Ctrl + F5）打开"表单明细数据"页面，确认高级筛选里不再出现"更多条件"按钮；
- 换用低权限账号重复验证，确保入口同样不可见；
- 对比静态资源的 `Last-Modified` / `ETag`，或页面引用的带哈希 JS 文件名是否已更新，确认浏览器加载的是新包而不是缓存里的旧包。

## 四、几个值得复用的经验

1. **MD5 校验不是仪式感**。包在传输过程中被截断、被降级替换都是真实发生过的事故。上传包与源包的 md5 逐台比对，一次 10 秒的操作能挡住一整类发布事故。

2. **备份目录名带日期**：`web-ui_bak20261226` 这样的命名让回滚命令可以不看文档直接写出来，也让多个历史版本共存时一目了然。

3. **`mv` 再换新目录，不要原地解压覆盖**。原地解压会残留旧文件——如果新包删掉了某个 JS chunk，旧的引用可能仍然存活，导致"以为修好了其实没有"。整目录替换能保证新旧包二选一，不存在混合态。

4. **多实例环境要有实例清单**。本次涉及 3 个 portal 实例 + 2 个独立应用（schedule、open）+ 3 个 Nginx 站点，共 8 个部署点。没有清单逐项打钩，漏掉一个实例就意味着漏洞依然存在——攻击者只需要一个未打补丁的入口。

5. **清单要可执行、可验证**。把实例清单写进 `for` / `while read` 循环，比手敲 8 遍路径可靠得多；替换后再用聚合哈希统一核验 8 个部署点，才能算真正闭环。

## 五、收尾思考：前端整改只是止血

必须坦诚地说：隐藏"更多条件"按钮只是**收敛了入口，不是修复了漏洞**。只要服务端接口仍然信任前端传参、不校验数据归属，攻击者依然可以直接调用接口构造筛选条件。

根治方案应当包括：

- **服务端强制鉴权**：在接口层校验当前用户对目标数据的可见范围，不依赖前端隐藏；
- **字段级权限控制**：敏感字段在序列化阶段按角色裁剪，而非靠前端不渲染；
- **回归测试**：整改后用低权限账号验证高级筛选确实不可用，并用接口工具（如 Burp / curl）直接请求确认服务端同样拦截。

前端整改 + 后端加固双管齐下，才能真正做到"防越权于未然"。
