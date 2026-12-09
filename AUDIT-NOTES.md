# 备份备注（ponytail）

> 本文件由备份流程自动添加，记录来源、审计结论与风险点，不代表安全背书。
> 视频来源：https://weixin.qq.com/sph/Am7P45IdFy（微信视频号「GitHub 近期最火的 10 个 skill」）

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/DietrichGebert/ponytail |
| 备份仓库 | https://github.com/cenjinqing/jscode_ponytail |
| 关系 | fork，默认分支 main |
| 许可证 | MIT |
| 星标 | 207,353（2026-12-09 查询） |
| 体积 | 12.8 MB |
| 语言 | JavaScript |
| 分支 / tag 页数 | 上游 1 / 1，备份 1 / 1（每页 100 条） |

## 用途

让 AI 优先复用现成代码，少写新行

## 审计结论

npm 无 preinstall/postinstall；安装走 `/plugin marketplace add`；含 Node 生命周期 hook（本地执行，不联网）；`__init__.py` 是 Hermes 插件注册；CI 仅 publish/test。**未发现后门**。

## 风险与注意事项

Cursor/Claude Code 集成会跑两个本地 Node 生命周期 hook，需本机装有 node；hook 只处理本地上下文，无外发。

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork**；本地同步：

```bash
git remote add upstream https://github.com/DietrichGebert/ponytail.git
git fetch upstream && git merge upstream/main
```
