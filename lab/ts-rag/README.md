# 时序预测 RAG 榜单维护指南

[在线榜单](https://angelicadahuric.github.io/lab/ts-rag/) · [论文总览](https://angelicadahuric.github.io/lab/ts-rag/#papers) · [公开 JSON](https://angelicadahuric.github.io/lab/ts-rag/data.json) · [在 GitHub 编辑](https://github.com/AngelicaDahuric/AngelicaDahuric.github.io/edit/main/source/lab/ts-rag/data.json)

## 日常更新

1. 在网页的「维护与接口」下载最新数据，保留一份原件。发布前在 GitHub 确认 main 上没有其他更新。
2. 用 UTF-8 编辑 JSON。只改论文资料时在 papers 中按 arXiv 编号定位。要改变榜单数值，请同步检查 groups 和论文的 results。
3. 在「维护与接口」选择修改后的 JSON，本机预览不会上传文件。核对受影响的榜单、论文链接、明细记录数和 CSV。刷新页面退出预览。
4. 打开 GitHub 编辑链接，使用有写权限的账号提交 data.json。也可以使用下方接口。只改数据无需改 HTML。仓库有分支保护时通过 PR 合并。
5. [检查 GitHub Actions](https://github.com/AngelicaDahuric/AngelicaDahuric.github.io/actions) 的 GitHub Pages - CI。完成后刷新线上页面，核对更新日期和改动。出现错误时从 GitHub 文件历史恢复上一个可用版本并提交。切勿直接改 gh-pages，它会被下次构建覆盖。

## 数据结构

源文件位于 main 分支的 `source/lab/ts-rag/data.json`。保留 version 为 1，updated 用 YYYY-MM-DD。网页按 papers 的数组位置编号，为保持历史编号请在末尾追加。可复制已有对象再逐项修改。

### papers 论文库及总览

- id 使用不带版本号的 arXiv 编号字符串，必须唯一。name、title、date、category 分别为方法名、论文全名、首发日和分类。
- status、evidence 表示公开状态和依据链接。venue、time、event、location 表示会议或期刊、会期或卷期、会期依据链接和地点。无法证实录用时保留「预印本」和「未披露」。
- team、setup、hardware、open、repo、summary 分别记录团队、复现条件、硬件、开源情况（是、否、待核）、代码链接和一句话要点。链接填 HTTPS 地址，无链接用空字符串。估算硬件要明确标注。
- results 为代表性结果数组，每项包含 ref（表号）、metric（实验设置和指标）、values（逐数据集结果）。文本换行用 JSON 的 \n。没有数据时填 []。该字段仅供阅读，不会自动生成排行榜。
- 如果只新增论文，暂时没有符合条件的实验，可以只追加 papers。PDF 和摘要地址由 id 自动生成。勿上传无权分发的文件。

### groups 参与计算的实验

每项只对应同一来源、基座、输入长度、预测跨度、指标与协议。不同协议拆成独立对象。以下仅演示结构，数字不应重复追加。

```json
{
  "paper": "2605.24911",
  "title": "ROAR · Chronos-Bolt",
  "ref": "表 1",
  "metric": "MSE",
  "kind": "同基座",
  "base": "Base",
  "data": {"Base": [0.362, 0.252], "ROAR": [0.339, 0.235]},
  "ds": ["ETTh1", "ETTh2"],
  "L": "512",
  "H": "64",
  "note": "K=10"
}
```

- paper 必须匹配 papers 中的 id。title 按「来源简称 · 基座名」书写，中点两边留空格。ref、note 记录原表及检索设置。L、H 用字符串。四跨度均值指 96、192、336、720 步。
- metric 使用 MSE、MAE 或 MASE，均为越低越好。ds 名称不要重复，data 每个方法数组与 ds 等长同序，值为正数。缺失不能填 0，按共同覆盖数据集拆组，不重复录入同一结果。
- base 是原表对照列的名字，必须出现在 data 中。Base 表示裸模型，FT 表示微调。没有裸模型时可用原表明确的参照方法。kind 为「同基座」或「跨模型」，后者只进实验大表。跨模型标题沿用「来源简称 · 原文方法对比」。
- 同一组合在每个数据集先按论文内取中位数，再对各论文的代表值取中位数。综合榜要求覆盖当前全部数据集并等权平均。大表保留原始行和原表名次。跨论文数值仍可能受切分、索引和训练设置影响。
- 直接引自原表的组合、方法原论文与复现实验来源要区分。变更基座名或方法名时统一拼写，必要时检查 index.html 中的别名映射。

## 接口

公开读取使用 GET https://angelicadahuric.github.io/lab/ts-rag/data.json 。浏览器预览和 CSV 仅用于本地操作。

授权写入采用 [GitHub Contents API](https://docs.github.com/en/rest/repos/contents#create-or-update-file-contents)。在可信环境里使用 GitHub CLI 登录持有目标仓库 Contents 写权限的账号。不要把令牌写进 JSON、网页、README 或 Git。下例使用 PowerShell 和 gh，先获取 main 上的版本用于编辑，再按原始 SHA 条件提交。每次使用新的工作目录，避免覆盖本地文件。

```powershell
$path = "repos/AngelicaDahuric/AngelicaDahuric.github.io/contents/source/lab/ts-rag/data.json"
$current = gh api "$($path)?ref=main" | ConvertFrom-Json
if (!$current.sha -or !$current.content) { throw "读取失败，请检查权限和文件大小" }
$file = Join-Path $PWD 'data.json'
if (Test-Path -LiteralPath $file) { throw "目录已有 data.json，请切换空目录" }
[IO.File]::WriteAllBytes($file, [Convert]::FromBase64String($current.content))
```

在同一会话中保留 $current，编辑并预览通过后执行以下命令。PUT 替换整份文件。提交会触发公开部署。

```powershell
$bytes = [IO.File]::ReadAllBytes($file)
$null = [Text.Encoding]::UTF8.GetString($bytes) | ConvertFrom-Json
$body = @{
  branch = "main"
  message = "Update TS-RAG data"
  sha = $current.sha
  content = [Convert]::ToBase64String($bytes)
} | ConvertTo-Json -Compress
$body | gh api --method PUT $path --input -
```

成功时核对返回的 commit.sha。403 时检查应用授权、仓库权限和分支保护。409 时重新读取并合并他人修改，勿用新 SHA 强行覆盖旧稿。422 时检查请求体和分支规则。接口验证 Git 提交权限，数据语义仍需维护者在发布前核对。
