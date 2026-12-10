---
type: "Ludus Gameplay System"
title: "追いつき"
description: "先に進んだ側の次の手を重くし、後続が追いつく形をターンのルールにする。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-10T00:00:00+09:00"
system_id: "system:board-card:catch-the-leader"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

先に進んだ側の次の手を重くし、後続が追いつく形をターンのルールにする。

# 設計思想

BoardGameGeek の Catch the Leader。細かい型は、先に進んだ側が重くなる、の1つ。

# 主要機能

- 進み具合
- 次の手の重さ
- 先に進んだ側が重くなる

# パターン

- 先に進んだ側が重くなる: 先に進んだ側ほど次の手が重くなり、後続が追いつきやすくなる。

# UXへの寄与

- [追いつく見通し](../../ux/9ca6888fe373b538.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [取引](./trading.md) の後に実装する。
