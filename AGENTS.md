# AGENTS.md

本文件为在 `E:\ytv-channels` 仓库中工作的 AI Coding Agent 提供项目结构、直连找源优先级、测速验证与 `output/live.m3u` 维护规范。

---

## 1. 仓库结构与职责

- `output/live.m3u`：核心线上产物，YTV 客户端读取的最终 M3U 播放列表（受 Git 追踪）。
- `output/zbty_blacklist.txt`：360 直播/主播黑名单配置文件（当前未被 `iptv_updater.py`、`update_hktw.py`、`sys/manage_server.py` 自动加载过滤，仅在后台 Git 推送时随同暂存）。
- `iptv_updater.py`：主更新脚本，负责拉取上游订阅、注入内置直连池、纯直连测速并生成 `output/live.m3u`。
- `update_hktw.py`：港澳台分组专项测速审计与就地热替换脚本。
- `up.ps1` / `一键更新IPTV直播源.bat`：更新入口脚本（`up.ps1` 支持自动 `git commit` 与 `git push origin main`）。
- `sys/`（`.gitignore` 已忽略）：本地可视化管理后台（`sys/manage_server.py` 监听 `127.0.0.1:8899`，`sys/manage.html` 为前端页面）。
- `.tmp/`（`.gitignore` 已忽略）：临时找源、抓包、嗅探、测速脚本与测试切片存放目录。

> 注意 `.gitignore` 配置：根目录的 `*.py`、`*.bat`、`*.ps1`、`sys/`、`.tmp/` 均被忽略，仅 `output/live.m3u` 及少数声明文件受 Git 追踪。

---

## 2. `output/live.m3u` 找源核心准则：双重直连优先

为 `output/live.m3u` 寻找、补充或替换直播源时，必须同时满足**网络路径直连**与**流地址直连优先**。

### 2.1 网络路径纯直连（硬性门禁）

- **拉取与测速分离**：提取上游订阅列表或网页嗅探时允许走代理（如 `iptv_updater.py --proxy` 或系统代理），但**直播流测速与可用性验证阶段严禁走代理**。
- **清除代理环境**：测速脚本必须清空进程内 `http_proxy`、`https_proxy`、`all_proxy`（含大写变量），设置 `NO_PROXY=*` / `no_proxy=*`，并使用无代理 Handler（如 `urllib.request.ProxyHandler({})`）。
- **防 Fake-IP DNS 劫持**：若本地 DNS 将域名解析为回环或代理保留段（`127.0.0.1`、`::1`、`127.255.*`、`198.18.*`、`198.19.*`、`fc00:`、`fdff:`、`fe80:`），必须通过阿里公共 DoH 直连解析真实公网 IPv4 后再发起连接：
  - DoH 接口：`https://223.5.5.5/resolve?name=<domain>&type=A`（请求头 `Host: dns.alidns.com`）
  - 参考实现：`iptv_updater.py` 中的 `is_fake_or_loopback_ip`、`resolve_real_public_ip` 与 `strict_direct_getaddrinfo`。

### 2.2 流地址直连优先级（P1 → P4）

在同等可播前提下，同一频道选源与排序严格按以下梯队优先：

1. **P1 — 原生 IP 直连 / 单播直连流（最高优先）**
   - 纯公网 IP + 端口直出媒体流（如 `:9901/tsfile/live/...`、`:25480/newlive/...`、`:8181/...`、`:82/...` 等 `.m3u8` / `.ts` / `.flv` / `.mp4` 直链）。
2. **P2 — 官方或稳定 CDN 原生直链**
   - 直连域名直接返回 M3U8 索引或媒体分片，不经过第三方 PHP 跳转或通用中转解析站。
3. **P3 — 第三方反代 / PHP 动态解析源（降级备选）**
   - 如 `live.php?id=...`、参数化中转解析域名（如 `?id=` 动态跳转）或反代分发源；仅在 P1/P2 源不足或不可用时补充，不得排在同频道可用 P1/P2 源之前。
4. **P4 — `webview://` 网页兜底（最后兜底）**
   - 仅当频道没有任何可用真实媒体流时保留（或遵守脚本特定保护规则，如 `update_hktw.py` 对 `Now新闻台` 强制附带 `webview://https://news.now.com/home/live`）。

### 2.3 真实流校验与测速标准

- **协议与黑名单**：仅接受 `http://`、`https://`（及兜底 `webview://`）；在加入列表及解析 M3U8 切片时均需排除 `iptv_updater.py` 的 `BLACKLIST_PATTERNS`（`feiyang666999/testvideo`、`sdr1080pvideo`、`backup.m3u8`）。
- **禁止仅凭 HTTP 200 判活**：必须实测读取流内容并校验：
  - 剔除伪装页：`Content-Type` 含 `text/html`，或响应前 8KB 含 `<html`、`<!doctype`、`<body`、`链接已失效` 均判无效。
  - 识别媒体特征：M3U8（含 `#EXTM3U` / `#EXTINF` / `#EXT-X-STREAM-INF`）、TS（以 `0x47` / `b"G"` 开头）、FLV（以 `b"FLV"` 开头或 MIME 含 `flv`）、MP4（前 12 字节含 `ftyp` / `moov`）或 MIME 含 `video` / `audio` / `octet-stream`。
  - M3U8 必须下钻分片：提取首个非 `#` 行构造分片 URL 并实测拉取；若返回仍为二级子 M3U8（含 `#EXTM3U` 或 `#EXTINF`），继续下钻拉取实际分片字节。
- **速度与超时阈值**：参考 `iptv_updater.py`，实测下载速度需 `>= 10.0 KB/s`（默认超时 `5s`，最多重试 `2` 次即 `3` 次尝试）；港澳台快测 `update_hktw.py` 默认超时 `3.0s`。
- **请求头保留**：需要特定 `User-Agent` 或 `Referer` 才能直连拉流的源，必须在测速和输出时一并带上。

### 2.4 写入排序与跨组同步约束

- **全量脚本与专项找源的差异**：
  - `iptv_updater.py` 全量运行时默认「存活旧源按 `orig_order` 排前 -> 新发现源按 `delay` 升序追加 -> 无真实流时用 `webview://`」。
  - Agent 专项找源并手动或脚本更新 `output/live.m3u` 时，应按 **P1 → P2 → P3 → P4** 分级排列同频道源，同级内按实测延迟升序排列；新增源前需对 URL 去重，保留原有仍可直连的高优先级源。
- **跨组同名频道同步**：`sys/manage_server.py` 保存时通过 `normalize_ch_key`（移除空白、下划线、连字符并转大写，如 `CCTV-5` 与 `CCTV5` 视为同一频道）以**首次出现分组的源列表强制覆盖后续分组中同名频道的源列表**。跨分组维护同一频道时需保持源一致，避免后台保存时被意外覆盖。

---

## 3. `output/live.m3u` 格式与分组规范

### 3.1 文件格式

- 文件编码为 UTF-8，行尾统一使用 `\n`，首行为 `#EXTM3U`，不要插入空行。
- 每条记录占两行：第一行为 `#EXTINF:-1 ...`，第二行为播放 URL。
- `#EXTINF` 标准属性格式：
  ```m3u
  #EXTINF:-1 tvg-id="频道名" tvg-name="频道名" tvg-logo="LogoURL" http-user-agent="UA" http-referer="Referer" group-title="分组名",频道名
  http://...
  ```
- **`http-user-agent` 与 `http-referer` 必须作为 `#EXTINF` 行内属性编写，禁止使用 `#EXTVLCOPT`**（现有脚本 `iptv_updater.py` 与 `sys/manage_server.py` 均只解析行内属性）。

### 3.2 分组顺序（`CHANNEL_CATEGORIES`）

标准 10 个固定分组及顺序：
1. `央视频道`
2. `卫视频道`
3. `广东频道`
4. `港澳台`
5. `少儿动画`
6. `新马海外`
7. `经典影视`
8. `经典剧场`
9. `体育频道`
10. `虎牙直播`

动态与兜底分组：
- `点播剧1`（由上游 `一起看` 映射）、`点播剧2`（由上游 `原创` 映射）
- `其他频道`（未匹配上述分类的兜底分组）

---

## 4. 常用运行命令

- **全量抓取与纯直连更新**：
  - `python iptv_updater.py`（默认 `--threads 50 --timeout 5 --limit 0`；可加 `--proxy http://127.0.0.1:7890` 仅用于提取订阅源）
  - `.\up.ps1`（默认 `-Threads 30 -Timeout 8 -Limit 10`，可选 `-AutoPush`）
  - `一键更新IPTV直播源.bat`（执行 `python iptv_updater.py --threads 10`）
- **港澳台专项检测与热替换**：
  - 只读审计：`python update_hktw.py --check`
  - 就地热替换：`python update_hktw.py --apply`（默认 `--timeout 3.0 --max-streams 2`）
- **启动本地管理后台**：
  - `python sys/manage_server.py`（默认端口 `8899`，可用 `--port` 指定或 `--no-browser` 禁用自动打开浏览器）

---

## 5. Agent 工作流与验证要求

1. **临时文件收口**：所有临时找源、嗅探、测速脚本及下载测试切片（`.py`、`.ts`、`.flv`、`.m3u8` 等）一律放入 `.tmp/` 目录，禁止遗留在根目录或 `output/`。
2. **修改后必验**：
   - 修改 `output/live.m3u` 后，必须对新增或变更的 URL 执行**纯直连**测速校验（不可依赖代理环境通过）。
   - 验证 `output/live.m3u` 语法完整性：首行 `#EXTM3U`、成对 `#EXTINF` + URL、无空行、无 `#EXTVLCOPT`、可被 `sys/manage_server.py` 的 `parse_m3u` 正常解析。
   - 若修改脚本逻辑，优先使用只读检查（如 `python update_hktw.py --check`）或在 `.tmp/` 隔离验证，确认无误后再写入 `output/live.m3u`。
3. **Git 提交原则**：默认仅在用户要求时执行提交或推送；推送范围以 `output/live.m3u`（及 `output/zbty_blacklist.txt` 如有变更）为主。
