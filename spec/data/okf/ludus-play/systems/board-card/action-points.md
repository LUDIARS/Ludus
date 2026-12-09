---
type: "Ludus Gameplay System"
title: "行動点"
description: "区切りごとに配られた回数を、候補の手へ分けて使うターンのルールにする。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-10T00:00:00+09:00"
system_id: "system:board-card:action-points"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

区切りごとに配られた回数を、候補の手へ分けて使うターンのルールにする。

# 設計思想

BoardGameGeek の Action Points。細かい型は、回数を分ける、その区切りは一つの手だけ、の2つ。

# 主要機能

- 配られた回数
- 使った回数
- 残っている回数
- 回数を分ける
- 一つの手だけ

# パターン

- 回数を分ける: 配られた回数を、複数の手へ分ける。
- 一つの手だけ: その区切りは、一つの手だけを行う。

# UXへの寄与

- [回数の見通し](../../ux/c0cf3ab82781c342.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [手札の取捨](./hand-management.md) の後に実装する。
