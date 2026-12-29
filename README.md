# AI Daily 20

每天 20 条有意思的 AI 资讯，供本地 AI 初筛 + 人工筛选，最后选出小红书选题。

## 流程
1. Muse 每天定时（北京时间约 08:30）精选 20 条，写入 `data/YYYY-MM-DD.json`，并更新 `data/latest.json`。
2. Muse 已用 dbskill 的 dbs-content-value 标准审核打分（dbs_score/verdict/audience/dbs_reason），20条均为审核后入选并按分排序。本地 AI 读取 `data/latest.json` 即可。
3. 人工再筛一遍，确定最终发小红书的内容。

## 数据格式（每条）
- title: 标题
- summary: 一句话说清发生了什么（通俗中文）
- why_interesting: 为什么有意思 / 讨论点
- comment_prompt: 抛给观众的问题
- source: 来源名称
- url: 原链接（可直接复制）
- date: 日期
- tags: 标签

## 网站
GitHub Pages 开启后：https://imgwho.github.io/ai-daily-20/
本地 AI 直接读：https://raw.githubusercontent.com/imgwho/ai-daily-20/main/data/latest.json
