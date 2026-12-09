---
type: "Ludus Gameplay System"
title: "同時選択"
description: "隠した手を、同じ時点で開いてから解決するターンのルールにする。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-10T00:00:00+09:00"
system_id: "system:board-card:simultaneous-action-selection"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

隠した手を、同じ時点で開いてから解決するターンのルールにする。

# 設計思想

BoardGameGeek の Simultaneous Action Selection。細かい型は、隠してから開く、の1つ。

# 主要機能

- 隠している手
- 開いた手
- 解決前
- 解決後
- 隠してから開く

# パターン

- 隠してから開く: 手を隠したまま決め、同じ時点で開いてから解決する。

# UXへの寄与

- [同時の見通し](../../ux/0aa945859d1acbc9.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [手順の予約](./action-queue.md) の後に実装する。
