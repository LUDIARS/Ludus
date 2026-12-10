---
type: "Ludus Gameplay System"
title: "手順の予約"
description: "実行より前に、数手の順番を決めておくターンのルールにする。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-10T00:00:00+09:00"
system_id: "system:board-card:action-queue"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

実行より前に、数手の順番を決めておくターンのルールにする。

# 設計思想

BoardGameGeek の Action Queue。細かい型は、先に順番を決める、の1つ。

# 主要機能

- 予約した順番
- 次に実行する手
- 未実行
- 実行済み
- 先に順番を決める

# パターン

- 先に順番を決める: 実行の前に、数手の順番を予約する。

# UXへの寄与

- [順番の見通し](../../ux/4888f4d14fcbbb69.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [行動点](./action-points.md) の後に実装する。
