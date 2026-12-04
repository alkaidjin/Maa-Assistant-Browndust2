# 已退役：自动钓鱼（AutoFishing）

- **退役日期**：2026-12-04
- **原因**（用户原话）：这个功能没有必要，且效率也不高，太过于鸡肋了。
- **状态**：已从用户包中移除；本目录是唯一存档，**不进发布包**（`data/maintainer/` 整目录由打包器排除）。

## 存档内容

| 文件 | 原路径（包内） | 说明 |
|---|---|---|
| `tasks/AutoFishing.json` | `tasks/AutoFishing.json` | PI v2 任务卡「自动钓鱼（低效版）」，含 `FishingSpot` / `FishingCount` 两个选项 |
| `pipeline/AutoFishing.json` | `resource/pipeline/AutoFishing.json` | 39 个节点：入口 `AutoFishing_Start` → 经营管理进图 → 钓鱼小游戏（Custom `FishingMinigame`）→ 卖鱼 |
| `agent/fishing.exe` | `agent/fishing.exe` | 自定义动作 `FishingMinigame` 的 Go 程序（2.5 MB） |
| `image/Fish/*.png` | `resource/image/Fish/` | 5 张模板：`BACK_FISH` / `FISHSPACE` / `FISHUP` / `SELL1` / `SELLALLFISHSURE` |

Go 源码本来就不进包，仍在维护者目录：`data/maintainer/agent/fishing/`（`fishing.go` 等）。
相关分析文档：`data/maintainer/钓鱼-模板与标定清单.md`、`data/maintainer/参考-MFABD2-钓鱼与套利-逆向与移植.md`、`data/maintainer/reviews/AutoFishing-复验报告.md`。

## 退役时一并清理的地方

- `interface.json`：删掉 `agent` 数组里的 `mxu_browndust_fishing` 项、`import` 里的 `tasks/AutoFishing.json`
- `data/maintainer/tools/build_release_zip.py`：删掉 `REQUIRED_FILES` 的 `agent/fishing.exe`、`EXCLUDE_DIRS` 的 `fishing`
- `.gitignore`：删掉 `!agent/fishing.exe`
- `data/retired_files.json` → `files`：登记 8 条（任务/pipeline/exe/5 张图），让 MXU 更新时从老用户目录里清掉
- 文档：README 功能概览、置顶 docx 的任务表都已去掉「自动钓鱼（低效版）」

## 恢复办法（万一以后要用）

1. 把本目录 4 类文件按「原路径」拷回去；
2. `interface.json` 的 `agent` 数组补回：
   ```json
   { "child_exec": "agent/fishing", "child_args": [], "timeout": 15000, "identifier": "mxu_browndust_fishing", "auto_reconnect": true }
   ```
   并把 `"tasks/AutoFishing.json"` 加回 `import`；
3. `build_release_zip.py` 的 `REQUIRED_FILES` 补回 `'agent/fishing.exe'`（`EXCLUDE_DIRS` 的 `fishing` 护栏建议一起补）；
4. `.gitignore` 补回 `!agent/fishing.exe`；
5. 从 `data/retired_files.json` 的 `files` 里删掉这 8 条，否则发布包里它会被当成退役文件剔除（`[V9]` 会报错）。
