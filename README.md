# AI Text Reviewer Skill 📝

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[繁體中文](#繁體中文-traditional-chinese) | [English](#english) | [日本語](#日本語-japanese)

An AI agent skill designed for professional text reviewing. It acts as an unbiased prompt engineer to eliminate discriminatory, politically biased, or inflammatory language while maintaining the author's original intent. 

Compatible exactly with **Gemini (Antigravity)**, **GitHub Copilot**, and **Claude IDE (Cursor)**.

---

## 繁體中文 (Traditional Chinese)

### 簡介
**Text Reviewer** 是一項 AI Agent 技能（Skill）。它指導 AI 扮演專業的提示詞工程師及文字工作者，參照軟體工程師 Code Review 的高標準，對使用者提供的文本進行嚴格的「文字審查」。這並非文字獄，而是確保文章用語精準、中立客觀、且不帶偏見。

### 核心功能
* **零偏見與歧視**：過濾種族歧視（例如將外勞修正為外籍移工）、性別、年齡、性向、身心障礙歧視與社經地位歧視。
* **無政治色彩**：不偏袒任何陣營（如小草、青鳥），剔除政治風向、政黨惡鬥或煽動群眾對立的敘述。
* **精準客觀**：消除模糊俚語與過度主觀的情緒化字詞。
* **標準化產出**：自動生成直觀的「表格化審查報告」，並提供客觀與溫和等多種不失原意的建議修改版本。

### 支援的 AI IDE 與安裝路徑
此專案已經將技能配置在各個平台預設讀取的路徑中，直接複製放進你的專案及可生效：
* **Gemini / Antigravity**: `.agents/skills/text_reviewer/SKILL.md`
* **GitHub Copilot**: `.github/skills/text_reviewer/SKILL.md`
* **Claude / Cursor**: `.claude/skills/text_reviewer/SKILL.md`

### 使用方法
在你常用的 AI 對話框中貼上你的文章，並直接請 AI 協助：
> 「請使用 `text-reviewer` 技能，幫我針對以下文字進行 Text Review：[在此貼上文字]」

---

## English

### Introduction
**Text Reviewer** is an AI Agent Skill that transforms your AI into a professional prompt engineer and copywriter. Inspired by rigorous software engineering Code Reviews, it conducts an in-depth "Text Review" on the content you provide. The goal is not censorship, but ensuring that your text is precise, neutral, objective, and completely free of bias.

### Core Features
* **Zero Bias & Discrimination**: Filters out racial, gender, age, sexual orientation, disability, and socioeconomic stigma (e.g., changing derogatory terms for migrant workers to neutral descriptions).
* **Politically Neutral**: Strips away political leanings, inflammatory remarks, or attempts to incite factional hostility.
* **Precise & Objective**: Eliminates vague slang and overtly emotional, subjective language.
* **Standardized Reports**: Automatically generates a structured tabular review report and provides multiple alternative revisions (e.g., objective vs. moderate tones).

### Supported IDEs & Paths
Simply clone this repository; the skill is already placed in standard directories automatically read by AI agents:
* **Gemini / Antigravity**: `.agents/skills/text_reviewer/SKILL.md`
* **GitHub Copilot**: `.github/skills/text_reviewer/SKILL.md`
* **Claude / Cursor**: `.claude/skills/text_reviewer/SKILL.md`

### Usage
Paste your text into your AI chat and prompt:
> "Please perform a Text Review on the following text using the `text-reviewer` skill: [Your Text Here]"

---

## 日本語 (Japanese)

### 概要
**Text Reviewer**（テキストレビューアー）は、AIをプロフェッショナルなプロンプトエンジニアおよびコピーライターとして機能させるAIエージェントスキルです。ソフトウェア開発における「コードレビュー」のような厳格な基準で文章をレビューします。言論統制ではなく、正確で中立的、そして偏見のない表現を確保することを目的としています。

### 主な特徴
* **偏見と差別の排除**: 人種、性別、年齢、性的指向、障害、社会的階級に関する差別的な表現をフィルタリングします。
* **政治的中立性**: 特定の政治的立場に偏らず、対立を煽るような表現を排除します。
* **正確性と客観性**: 曖昧な俗語や過度に感情的・主観的な言葉を修正します。
* **標準化されたレポート**: 表形式のレビューレポートを自動生成し、客観的・穏健なトーンなど、文脈を維持した複数の修正案を提案します。

### 対応するAIエディタとパス
リポジトリをプロジェクトのルートに配置するだけで、各プラットフォームの標準パスにスキルが適用されます：
* **Gemini / Antigravity**: `.agents/skills/text_reviewer/SKILL.md`
* **GitHub Copilot**: `.github/skills/text_reviewer/SKILL.md`
* **Claude / Cursor**: `.claude/skills/text_reviewer/SKILL.md`

### 使い方
AIチャットに文章を貼り付け、次のように指示してください：
> 「`text-reviewer` スキルを使用して、次の文章のテキストレビューを行ってください： [ここに文章を入力]」

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
