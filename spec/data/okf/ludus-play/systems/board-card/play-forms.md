---
type: "Ludus Gameplay System"
title: "遊びの型"
description: "競争、偶然、なりきり、目まいの4つの動因と、自由な遊興からルールのある遊戯までの傾きで、ターンの仕組みを読み分ける。さらにルール、プレイ中の振る舞い、起こしたい感情の3層で、同じ仕組みを設計と体験の両側から見る。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-09T00:00:00+09:00"
system_id: "system:board-card:play-forms"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

競争、偶然、なりきり、目まいの4つの動因と、自由な遊興からルールのある遊戯までの傾きで、ターンの仕組みを読み分ける。さらにルール、プレイ中の振る舞い、起こしたい感情の3層で、同じ仕組みを設計と体験の両側から見る。

# 設計思想

Roger Caillois『Les jeux et les hommes』(1958、英訳 Man, Play and Games, 1961) は遊びを agon、alea、mimicry、ilinx と、paidia から ludus への傾きで分ける。Hunicke, LeBlanc, Zubek (2004) の MDA は、設計者が触れるルール、プレイ中に起きる振る舞い、プレイヤーに起こる感情を因果でつなぐ。細かい型は、技能どうしの勝負、結果を運に渡す、誰かになりきる、感覚を揺らす、ルールの薄い遊興、ルールの厚い遊戯。

# 主要機能

- 競争と偶然
- なりきりと目まい
- 自由な遊興とルールのある遊戯
- ルール・振る舞い・感情の3層

# パターン

- 技能どうしの勝負: 同じ条件で、うまさを比べる。
- 結果を運に渡す: うまさではなく、出た結果に従う。
- 誰かになりきる: 自分とは別の役を引き受ける。
- 感覚を揺らす: 目まいや高揚そのものを遊ぶ。
- ルールの薄い遊興: その場の勢いで、形が決まっていない。
- ルールの厚い遊戯: 手順と禁止が、先に決まっている。

# UXへの寄与

- [遊びの言語](../../ux/0c44824d1b4ddcc1.md)

# ドメイン要素

- [アクターと役割](../../domains/actors.md)
- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [プッシュユアラック](./push-your-luck.md) の後に実装する。
