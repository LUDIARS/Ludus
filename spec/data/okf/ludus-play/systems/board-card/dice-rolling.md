---
type: "Ludus Gameplay System"
title: "賽を振る"
description: "手を決めたあとで、賽の結果がその手を変えるターンのルールにする。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-10T00:00:00+09:00"
system_id: "system:board-card:dice-rolling"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

手を決めたあとで、賽の結果がその手を変えるターンのルールにする。

# 設計思想

BoardGameGeek の Dice Rolling。細かい型は、選んだ後に賽が来る、の1つ。

# 主要機能

- 賽の出目
- 出目が変える手
- 選んだ後に賽が来る

# パターン

- 選んだ後に賽が来る: 手を決めたあとで、賽の出目がその手を変える。

# UXへの寄与

- [賽の見通し](../../ux/7d79cc084fbbce30.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [追いつき](./catch-the-leader.md) の後に実装する。
