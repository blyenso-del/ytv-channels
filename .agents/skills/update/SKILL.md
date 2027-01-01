---
name: update
description: >-
  按指定频道组名称（如“/update 央视”、“/update 卫视”、“/update 港澳台”）自动执行
  GitHub 活跃仓库猎源、旧源纯直连体检、可选 OpenCV 防静止画面检测、按 P1->P2->P3
  分级合并写入 output/live.m3u 并完成格式与解析校验。
  Use this skill when the user asks to update, refresh, hunt, or clean IPTV live sources
  for a specific channel group (e.g., `/update 央视`, `/update 卫视`, `/update 港澳台`).
---

# 频道组直播源更新技能 (`/update <分组名>`)

用于按频道组自动执行「拉取 → 纯直连体检 → 可选防静止画面检测 → P1→P2→P3 合并 → 校验」全流程。

## 支持的分组参数（支持简称）

| 输入 | 映射分组 |
| :--- | :--- |
| `央视` / `央视频道` / `cctv` | `央视频道` |
| `卫视` / `卫视频道` / `ws` | `卫视频道` |
| `广东` / `广东频道` | `广东频道` |
| `港澳` / `港澳台` / `hktw` | `港澳台` |
| `少儿` / `少儿动画` | `少儿动画` |
| `新马` / `海外` / `新马海外` | `新马海外` |
| `影视` / `经典影视` | `经典影视` |
| `剧场` / `经典剧场` | `经典剧场` |
| `体育` / `体育频道` | `体育频道` |
| `虎牙` / `虎牙直播` | `虎牙直播` |

## 执行步骤

1. **先做只读审计与猎源验活**（报告输出至 `.tmp/update_<分组>_result.json`，不直接改 `output/live.m3u`）：
   ```powershell
   python .agents/skills/update/scripts/update_group.py --group "<分组名>"
   ```
   - 港澳台或需要防静止画面检测时，追加 `--check-motion` 与 `--code-search`（及按需 `--days 60`）：
     ```powershell
     python .agents/skills/update/scripts/update_group.py --group "港澳台" --channels "翡翠台,无线新闻台" --days 60 --code-search --check-motion
     ```
2. **向用户展示汇总结果**（旧源存活/失效数、新可用源 P1/P2/P3 分布，及若有疑似串台或静止画面剔除明细），确认后再写回。
3. **用户确认后写入并校验**：
   ```powershell
   python .agents/skills/update/scripts/update_group.py --group "<分组名>" --apply
   ```
   脚本 [update_group.py](./scripts/update_group.py) 会自动：
   - 剔除失效旧源（以及启用 `--check-motion` 时的静止/黑屏流）；
   - 按 `P1 → P2 → P3 → P4` 与实测 `delay_ms` 升序合并，每频道保留 Top 8（可用 `--top` 调整）；
   - 同步跨组同名频道（`normalize_ch_key`）；
   - 校验 UTF-8、纯 `\n`、首行 `#EXTM3U`、无空行、无 `#EXTVLCOPT` 及 `sys/manage_server.py` `parse_m3u` 可解析；
   - `Now新闻台` 保留 `webview://https://news.now.com/home/live` 兜底。
4. **Git 提交原则**：默认不自动提交或推送；仅在用户明确要求时执行 `git add output/live.m3u && git commit && git push origin main`。

## 约束

- 测速阶段强制纯直连（清空代理、`NO_PROXY=*`、阿里 DoH 防 Fake-IP），严格遵循 `AGENTS.md` 双重直连准则。
- 所有中间报告与测试切片均放在 `.tmp/` 下。
- 若某频道验活后无任何可用源，脚本自动保留该频道旧源并在报告中提示，避免误清空。
