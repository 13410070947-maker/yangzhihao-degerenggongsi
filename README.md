# 抖店品退申诉台 · 开放 Skill

抖店（抖音小店）异常售后 / 品退（品质退货）举报申诉的开源 Skill 与话术模板，**完全公开，任何人可直接下载使用**。

## 里面有什么

| 目录 | 内容 |
| --- | --- |
| [`quality-appeal-workflow/`](./quality-appeal-workflow/) | 品退申诉助手完整流程 + 话术模板库 + MIT 许可 |
| [`quality-appeal-workflow/SKILL.md`](./quality-appeal-workflow/SKILL.md) | 9 步 SOP、争议类型判定、理由生成规则、四段输出、台账字段、合规边界 |
| [`quality-appeal-workflow/references/appeal-templates.md`](./quality-appeal-workflow/references/appeal-templates.md) | 三类型举报理由、买家沟通版、仲裁留证版、其他异常售后要点 |

## 一句话介绍

先读每条售后的申请原因和买家原话，判定争议类型，生成针对性（不套模板）的 100 字平台举报理由 + 买家沟通话术 + 仲裁留证要点，并登记申诉台账便于回溯；不做自动点击、不绕过平台审核，确属质量问题的优先退换补发。

## 怎么下载使用

```bash
git clone https://github.com/13410070947-maker/yangzhihao-degerenggongsi.git
```

或直接在 GitHub 上浏览、复制文本；装进支持 Skill 的 AI 助手时，把 `SKILL.md` 与 `references/` 放进 skills 目录并命名为 `quality-appeal`。

详细用途说明、适用人群和使用方式见 [`quality-appeal-workflow/README.md`](./quality-appeal-workflow/README.md)。

## 许可

MIT，可自由下载、使用、修改、商用，保留版权声明即可。内容为通用运营参考，不构成法律意见；请以抖店官方最新规则为准。
