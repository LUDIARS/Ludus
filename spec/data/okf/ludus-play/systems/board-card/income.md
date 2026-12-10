---
type: "Ludus Gameplay System"
title: "収入"
description: "区切りごとに決まった通貨が入る形を、ターンのルールにする。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-10T00:00:00+09:00"
system_id: "system:board-card:income"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

区切りごとに決まった通貨が入る形を、ターンのルールにする。

# 設計思想

BoardGameGeek の Income。細かい型は、区切りごとに入る、維持のために払う、の2つ。

# 主要機能

- 入る量
- 払う量
- 所持
- 区切りごとに入る
- 維持のために払う

# パターン

- 区切りごとに入る: 一区切りの終わりに、決まった量の通貨が入る。
- 維持のために払う: 残しているものを置き続けるため、区切りごとに通貨を払う。

# UXへの寄与

- [入りの見通し](../../ux/fc7a2731dd30772c.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)
- [リソースと経済](../../domains/resources-and-economy.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [同時選択](./simultaneous-action-selection.md) の後に実装する。
