# 人生回忆录（life_story）

个人回忆录制作服务项目。此仓库处于初始化阶段，尚无产品代码。

前期需求讨论涉及手机访谈、个人资料整理、内容审阅和电子版及实体回忆录交付。需求原文与待决事项以知识库为准；本仓库不复制正式规格。安卓、鸿蒙适配、模型、语音方案、印制规格、价格、预算及上线时间均需按已确认需求继续细化，不预设技术栈。

## 开发入口

Git 根目录：`/home/gawain/projects/life_story/03_code/app`。工程指导见上级 `../repo_readme_for_ai.md`。正式知识库：`/mnt/e/Syncthing/Gawain-Knowledge/20_Wikis/life_story/index.md`。

当前无安装、启动或测试命令，仓库中也没有 `tests/` 目录。可用以下命令核对仓库内容，但不要将空仓库检查视为产品验证：

```bash
git ls-files
```

## 目录导航

| 路径 | 内容 |
| --- | --- |
| [`README.md`](README.md) | 本说明 |
| [`AGENTS.md`](AGENTS.md) | 代码代理在本仓库内的工作规则 |
| [`change_log.md`](change_log.md) | 兼容指针，工程变更记录统一写入仓库外的项目知识目录 |
| `.gitignore` | 忽略密钥、数据、缓存等 |

## 数据和交付

数据位于 `/home/gawain/data/life_story`，交付位于 `/home/gawain/projects/life_story/05_delivery`，运行状态位于 `/home/gawain/projects/life_story/06_runtime`，均在本仓库外。不得提交用户录音、照片、证书、成书文件、凭据、缓存或运行日志。
