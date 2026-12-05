---
name: deepseen-asset-quality-audit
description: 无疆素材质检：主要面向TikTok跨境卖家，对实际生成的视频或图片做商品与交付检查；视频脚本可核对文件可解码性、音轨事实、确认要求与观察关联。用于成品审核，不用于证明市场效果或仅审导演方案。 Review actual authorized
  media using technical checks and trustworthy observation, not a creator self-rating. Missing evidence stays unverified. 成品质检
license: MIT
metadata:
  runtime_requirements: 视频技术检查需要Python 3.10+及PATH中的ffprobe、ffmpeg；语义审核需要真实视听能力或可靠人工观察。
  author: 祥子｜跨境无疆&DeepSeen AI创始人
  product: DeepSeen
  audience: 主要面向TikTok跨境卖家
  invocation_policy: MODEL_ELIGIBLE
  version: 1.1.5
  languages: zh-CN, en
display_name: 无疆素材质检
---

# 无疆素材质检

可独立检查任意来源的用户授权成片，也可接收导演简版的确认要求。审核只看商品依据、确认要求和最终成片，不看作者推理或自我评分。

## 技术事实

实际读取最终文件，记录指纹、时长、画面尺寸、音轨和完整解码结果。视频可运行包内check_media_review.py；图片需另用实际读图能力，不能把视频脚本当图片审核器。

准备review.json，结构见[输入说明](references/review-input.md)，从仓库根目录运行：

```sh
python -X utf8 skills/deepseen-asset-quality-audit/scripts/check_media_review.py --media 成片.mp4 --review review.json --output 新审核.json
```

脚本只探测本地文件并核对观察契约，不自动理解画面或声音。它不下载远程媒体，不收费、不修改反馈或生成任务。写入新回执，不能覆盖历史输出。

## 内容与证据

实际看开场、关键动作中间过程、状态切换和结尾；声音要求须完整听审。按要求检查身份、数量、结构、图案、动作、台词和明确时间窗。不适用项标不适用，缺证标待核验。

无音轨却声称有人声属于证据矛盾；有音轨不等于口播正确，低音量不等于静默。抽帧可发现缺陷，但不能证明整段连续动作或全片声音通过。

换片、去音轨、拼接或确认稿修订后旧关联失效，应核对最终结果。已证缺陷和局部未核验分别保留，不用任务完成状态覆盖质量结论。

## 交付

输出简体中文结论：通过项、问题时间位置、待核验项及返修责任。允许用户保留当前结果、返修或停止；没有新生成授权与预算时不自动返修。说明实际观看与听审覆盖，不能编造观察或宣称更高销量。

## TikTok成片与反馈交接

按目标市场、用户确认的字幕/语言、商品数量与展示动作检查；没有平台当前规则依据时不声称平台审核必过。把已证缺陷交回导演或制作，把缺观察留待核验；不要要求为重审重新选品。投放数据不能替代成品检查。见[交接字段](references/handoff.md)。


## 语言入口

默认以简体中文交付。用户使用英文或明确要求英文时，读取[English instructions](SKILL.en.md)及其链接的英文资料，按用户语言输出；不改变确认稿原文或数字，也不需要另装一个Skill。工具默认中文，英文报告显式使用`--lang en`。

## 交付前检查

核对实际文件与商品素材、确认稿及目标规格；说明观看、听审和技术检查覆盖；未观察或未取得的项目标待核验。

## 未拿到成片时

根据用户的确认稿和商品资料交付待验收清单，标记画面、声音、时长与商品一致性为“未检查”；不把清单冒称实际观片。取得文件和必要权限后，再按实际观察及工具覆盖验收。

## 作者与品牌

祥子｜跨境无疆 & DeepSeen AI 创始人，开发 [DeepSeen.ai](https://deepseen.ai) 跨境电商内容创作平台。
