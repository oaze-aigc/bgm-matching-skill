<div align="center">

# 🎵 BGM匹配 Skill

**给画面找对的音乐：先看情绪曲线，再选曲、卡点、混音，版权一起查。**

![触发词](https://img.shields.io/badge/触发词-帮我配BGM-1f6feb?style=for-the-badge)
![Muse](https://img.shields.io/badge/Muse-Skill-8957e5?style=for-the-badge)
![License](https://img.shields.io/github/license/oaze-aigc/bgm-matching-skill?style=for-the-badge&color=07c160)
![Stars](https://img.shields.io/github/stars/oaze-aigc/bgm-matching-skill?style=for-the-badge&color=f0b429)

</div>

---

## 这是什么

一个给 Muse 用的**BGM匹配标准 Skill**（百个 Skill 计划 · 音频音乐类）。触发词：**「帮我配BGM」**。

它把流程写死成可复现的工作流：先讲边界、一次问清需求、按步骤执行、交付前逐项验收——不靠临场发挥，不硬承诺做不到的事。

## 安装

把仓库链接发给你的 Muse，说一句：

> 学这个 skill：https://github.com/oaze-aigc/bgm-matching-skill

或手动安装：

```bash
git clone https://github.com/oaze-aigc/bgm-matching-skill.git
cp -r bgm-matching-skill ~/workspace/custom-skills/bgm_matching
```

## 使用

装好后直接说触发词，例如：

- 「帮我配BGM：1 分钟旅行 Vlog，治愈感，发抖音，个人号。」
- 「帮我配BGM：产品广告 30 秒，商用投流，要热血节奏，版权要干净。」
- 「帮我配BGM：搞笑猫视频，要卡点转场的那种。」

## 工作流一览

- **第一步：拆情绪曲线**：把视频按段落标情绪与能量（开场/铺垫/高潮/收尾），BGM 的起伏要跟画面走；先定每段需要什么感觉，再找曲，不要先找曲再硬套画面。
- **第二步：选曲给候选**：每段给 2–3 首候选并说明匹配理由（节奏/编曲/情绪）与授权状态；优先免版税曲库与平台曲库（注明适用范围），热门曲明确标「需授权」。
- **第三步：卡点与剪辑**：找音乐的节拍点/副歌进入点对齐画面高潮；不够长循环拼接、太长在乐句完整处剪断并淡出；转场处可用音乐停顿/鼓点做强调。
- **第四步：混音交付**：对白段 BGM 压低、纯画面段放开；整体响度与峰值控制；导出前手机外放试听。

## 适合谁

- 给短视频/Vlog/广告配乐的剪辑与创作者
- 不知道什么画面配什么音乐的新手
- 需要避开版权雷的商用视频制作者

## 边界（实话版）

- **版权是红线**：热门歌曲直接当 BGM 发布可能被静音/下架/索赔；商用必须走授权或免版税曲库，授权范围（平台/期限/商用）逐条确认并记录。
- **平台曲库≠全网授权**：抖音/快手曲库里的歌通常只授权在该平台内使用，搬到其他平台或商用广告要重新确认。
- **推荐不等于能用**：给出曲目建议时同步标注授权状态（免版税/需授权/仅平台内），不确定的明说不确定。
- **音量别盖人声**：BGM 是氛围不是主角，有对白时自动压低（ducking），别让观众听不清说话。

## 文件说明

- `SKILL.md`：Skill 本体（name: `bgm_matching`）
- `skills/bgm-matching/SKILL.md`：镜像，兼容按目录发现 Skill 的工具
- `skill.yaml`：元数据（版本 0.1.0）
- `CHANGELOG.md`：版本记录

## License

MIT © 2026 oaze-aigc（小羊）
