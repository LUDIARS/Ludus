---
type: "Ludus Gameplay System"
title: "取引"
description: "持っている通貨や品を、別の種類と交換するターンのルールにする。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-10T00:00:00+09:00"
system_id: "system:board-card:trading"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

持っている通貨や品を、別の種類と交換するターンのルールにする。

# 設計思想

BoardGameGeek の Trading。細かい型は、別のものへ変える、の1つ。

# 主要機能

- 出す種類
- 受け取る種類
- 交換後の所持
- 別のものへ変える

# パターン

- 別のものへ変える: 持っている通貨や品を、別の種類と交換する。

# UXへの寄与

- [交換の見通し](../../ux/5433a2e4892eecf6.md)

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

- [市場](./market.md) の後に実装する。
