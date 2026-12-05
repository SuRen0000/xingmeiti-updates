# 星媒体复刻版 · 更新源

这个仓库**只用来分发更新**（GitHub Release），不存放源代码。

## 客户端怎么拿更新

程序内置更新通道，优先级：

1. 环境变量 `XM_UPDATE_FEED`
2. `<安装目录>\data\update-feed.json`
3. `<安装目录>\app\update-feed.json`（随安装包发布，装完即可更新）

feed 地址（latest 永远指向最新一次发布）：

```
https://github.com/OWNER/REPO/releases/latest/download/feed.json
```

程序右下角会提示「发现新版本 X（当前 Y）」，点「立即更新」即自动下载、校验 sha256、备份旧文件并替换，重启生效；可在设置里回滚。

## 发版怎么做

```powershell
# 1) 出增量包（在源码目录执行）
python -X utf8 tools/release.py --version 1.3.4 --notes "改了什么"

# 2) 发布到本仓库的 Release
python -X utf8 tools/publish_update.py --auto --repo OWNER/REPO
```

Release 里会有：

| 文件 | 用途 |
|---|---|
| `feed.json` | 版本清单（程序读这个） |
| `patch-<ver>.zip` | 增量更新包（只含 app/ 下的代码与静态资源） |
| `manifest-<ver>.json` | 文件级 sha256 清单 |

## 安全约定

- 增量包只允许改 `app/`、`static/`、`replica/`、`assets/` 与 `app.py`、`server.py`、`version.json`、`使用说明.md`
- 运行时目录（`data/`、`output/`、`materials/`）与运行时（`py/`）永不覆盖
- 每个文件逐一校验 sha256，任一不符即整包拒绝
- 更新前自动备份到 `data/_backup/<旧版本>_<时间戳>/`，保留 3 份，可一键回滚
