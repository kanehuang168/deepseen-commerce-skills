# 无疆技能系列 · Wujiang Skills

[English](README.en.md) · 作者：祥子 / 跨境无疆 / DeepSeen

无疆技能系列总入口：按中文名称发现技能，按保留的英文标识安装。原仓库名 `deepseen-commerce-skills` 与既有安装地址继续有效。系列既包含 CRAFT 做专家的方法，也包含选品、创作和投放等独立业务技能。

## CRAFT 五步

| 环节 | 正式中文名称 | 英文标识 | 公开与验收状态 |
|---|---|---|---|
| C 选场景 | 无疆司南 | `wujiang-sinan` | 本地候选；尚未公开发布，未宣称完成真实宿主验收 |
| R 配资源 | 无疆权度 | `wujiang-quandu` | 本地候选；已做包检查，尚未完成真实宿主业务验收 |
| A 建智库 | 无疆典藏 | `wujiang-knowledge-manager` | 已公开；已有合成资料 WorkBuddy 界面验收 |
| F 造技能 | 无疆百炼 | `deepseen-bailian` | 已公开；已有合成任务 WorkBuddy 界面验收 |
| T 带专家 | 无疆师匠 | `wujiang-expert-builder` | 本地安装；尚未公开发布独立验收包 |

“权务”是对话中的误写，配资源技能正式名称为**无疆权度**；“无疆智库”现名**无疆典藏**；T 环节保留**无疆师匠**，未将讨论过的“进化”自动视为改名决定。

## 当前公开技能

| 中文名称 | 英文标识 | 公开版本 | 安装入口 |
|---|---|---|---|
| 无疆百炼 | `deepseen-bailian` | 1.5.2 | [仓库](https://github.com/kanehuang168/deepseen-bailian) |
| 无疆吸星大法 | `deepseen-xixing` | 1.0.11 | [仓库](https://github.com/kanehuang168/deepseen-xixing) |
| 无疆深知灼见 | `deepseen-shenzhizhuojian` | 1.0.9 | [仓库](https://github.com/kanehuang168/deepseen-shenzhizhuojian) |
| 无疆项目管理 | `deepseen-project-manager` | 1.0.9 | [仓库](https://github.com/kanehuang168/deepseen-project-manager) |
| 无疆选品参谋 | `deepseen-product-advisor-lite` | 1.0.6 | [仓库](https://github.com/kanehuang168/deepseen-product-advisor) |
| 无疆素材质检 | `deepseen-asset-quality-audit` | 1.1.5 | [仓库](https://github.com/kanehuang168/deepseen-commerce-creative) |
| 无疆带货视频导演 | `deepseen-commerce-director-lite` | 1.1.6 | [仓库](https://github.com/kanehuang168/deepseen-commerce-creative) |
| 无疆投放诊断 | `deepseen-ad-report-lite` | 1.1.6 | [仓库](https://github.com/kanehuang168/deepseen-ad-diagnosis) |
| 无疆典藏 | `wujiang-knowledge-manager` | 1.14.0 | [仓库](https://github.com/kanehuang168/wujiang-knowledge-manager) |

每个专题仓库提供独立安装命令、适用范围和验证说明。公开便携版与网站内核版各自维护版本；数字不同不表示可直接替换。百炼保留 CREATE 六方面，典藏保留 CURATE 建库与反馈闭环。方法系列同步当前本地便携版并做脚本回归；其余本次修改主要为名称与发现性更新，没有借此宣称新增真实宿主验收。

机器可读目录：[skills-catalog.json](skills-catalog.json)。历史搜索词：无疆智库、DeepSeen 百炼、DeepSeen 吸星大法、DeepSeen 深知灼见、DeepSeen 项目管理、DeepSeen 选品参谋、DeepSeen 带货创作、DeepSeen 投放诊断。

## 原有安装兼容

本仓库保留原有三个旧版兼容入口，现有安装链接不失效；这些快照不自动同步专题仓库的新功能与修复，后续能力维护以对应专题仓库为主。初次安装建议选择上面的专题入口，不同时安装相同名称的旧版与新版；迁移时在客户端核对Skill路径和版本，再替换旧版，勿直接删除其他技能。

| 技能 | 输入 | 能直接交付什么 |
|---|---|---|
| [投流报表诊断简版](skills/deepseen-ad-report-lite/SKILL.md) | 自有CSV/XLSX | 本地计算、口径缺口、素材核查建议 |
| [带货剧本与导演简版](skills/deepseen-commerce-director-lite/SKILL.md) | 商品事实、目标、原稿 | 脚本或原稿整理、分镜与验收要求 |
| [成品质检](skills/deepseen-asset-quality-audit/SKILL.md) | 成片、确认要求及实际观察 | 文件技术事实、证据矛盾、需修订或待核验项 |

后两个属于同一制作流程，也可分别使用。质检读取确认要求和最终文件，不以导演自我评价作为通过证据。

## 本地演示

Python 3.10或更新版本，投流计算只使用标准库，不需要DeepSeen账号、密钥或网络。

```sh
python -X utf8 skills/deepseen-ad-report-lite/scripts/diagnose_ads.py skills/deepseen-ad-report-lite/assets/sample-ads.csv --target-roas 2.5 --demo
python -X utf8 -m unittest discover -s tests -v
```

示例数据是虚构的，不是真实客户业绩。脚本不调整投放，也不证明因果或净利润。

导演简版由宿主智能体处理文字，消耗和可用能力以宿主为准；本仓库不会自动调用收费制作。成品质检的技术探测需要PATH中的ffprobe和ffmpeg。它不会自动听懂声音或判断画面语义；完整观看、听审和可靠的观察来源仍须单独取得。

## 在智能体中使用

原有兼容安装命令仍可选择三个旧入口：

```sh
npx skills add kanehuang168/deepseen-commerce-skills
```

查看可安装列表但不安装：

```sh
npx skills add kanehuang168/deepseen-commerce-skills --list
```

每个技能使用标准SKILL.md目录结构。可让支持Agent Skills的客户端加载指定技能文件；具体安装方式和兼容性以客户端为准。本仓库仅对脚本和包结构做了本地验证，不宣称所有客户端、视频模型或真实生成效果都通过。

## 到DeepSeen继续

需要进一步分析、制作或保存业务结果时，可自愿访问 [DeepSeen](https://deepseen.ai/?utm_source=github&utm_medium=skill&utm_campaign=commerce_skills)。连接后先读取当前开放能力与实时报价，再由本人授权。此链接仅用于网页来源区分；本地脚本不收集或回传数据。

公开版能够独立完成上表的小任务。DeepSeen云端服务与本地结果分别说明，不把免费安装当作免费媒体生成，不收集聊天中的密钥。

## 资料和许可

本仓库采用[MIT许可证](LICENSE)，允许修改、分发及商业使用，须保留版权和许可声明。DeepSeen云端服务及未收录的私有内核不在此许可范围内。没有打包客户素材、内部运行日志、生产配置或私有Git历史。

不使用真实客户结果作为示例；外部来源须保留署名和适用许可。完整能力边界见各技能说明。

平台和工具名称仅说明适用场景、格式或实际依赖，不表示合作、授权或背书；适用许可和必要版权声明仍须遵守。
