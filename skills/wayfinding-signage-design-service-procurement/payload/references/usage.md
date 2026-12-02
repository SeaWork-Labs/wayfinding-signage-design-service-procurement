# 调用组件使用说明

## 当前验收状态

本目录脚本以项目既有世舶 Agent 查询组件为基础，仅调整帮助文字和导示/导视系统设计服务默认关键词。本次没有运行查询脚本、读取密钥或发送业务 API 请求。脚本执行、术语召回效果、账户授权、实际接口响应及平台运行均未验证。

## 前提与凭据

- Python 3；脚本仅使用标准库，不自动安装依赖。
- 从运行平台安全凭据库或受限环境变量读取 `BBIAO_API_KEY`。不要把密钥写入命令行参数、脚本、聊天或普通日志。
- `BBIAO_SERVER_URL` 可选，默认 `https://gate.gov-bid.com`。自定义 HTTPS 域名须用户确认并使用 `--allow-server-host <已确认主机名>` 显式允许；脚本阻止重定向，避免凭据转发。
- 缺少密钥时停止，不发送业务请求。`--dry-run` 仅预览查询计划、不联网；本次未运行任何模式。

## 查询入口和默认范围

以下命令为调用示例，不代表本次已经执行：

```text
python scripts/query_bid.py query --dry-run
python scripts/query_bid.py query --area 江苏 --page-size 10
python scripts/query_bid.py query --keyword "导视系统设计服务|标识导向系统设计" --classes "采购意向,招标信息"
python scripts/query_bid.py query --start-date 2026-09-01 --end-date 2026-10-01 --page 2
python scripts/query_bid.py analysis --area 江苏
python scripts/query_bid.py detail --id <实际记录ID> --publish-time "<实际发布时间>" --include-content
```

默认关键词为 `导示系统设计服务|导视系统设计服务|导向标识系统设计|标识导视方案设计|空间导视设计服务|导视规划设计`。可用 `--keyword` 覆盖；Agent 接口关键词中空格表示 AND、竖线表示 OR。记录 ID 与发布时间必须来自真实响应或用户文件，不照抄占位示例。

- `query` 默认全国近30个自然日（含执行日、Asia/Shanghai）、第1页、每页10条，类别 `采购意向,招标信息`。
- `analysis` 默认近6个月、最多5页作为样本；不将有限样本称为市场总体。
- 接口没有已核实的导示/导视设计服务专属分类字段；需按返回标题/正文筛选。标识成品、数字导览硬件/软件以及制作安装综合包不自动归为独立设计服务采购。
- 输出为 JSON，含查询条件、记录、分页状态、调用次数及错误类别。优先复用列表已有字段；正文未核验时标“待核验”，不自动下载全部附件。
- 接口定义、响应和分页要求见同目录 `bbiao-api-contract-v1.112.md`。该摘要依据用户提供的 v1.112 文档，不证明服务当前可用或账户授权有效。

## 失败处理

缺密钥、鉴权/权限/额度错误、业务失败或响应结构异常不得当成无结果。不要循环调用绕过权限或额度限制。向普通使用者简短说明是否发出请求、失败原因及下一步；接口维护问题由维护方处理。
