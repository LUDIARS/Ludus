---
type: "Ludus Gameplay System"
title: "セットコレクション"
description: "同じ種類や決まった組み合わせを揃えるターンのルールで、揃えたまとまりに報酬を与える。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-09T00:00:00+09:00"
system_id: "system:board-card:set-collection"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

同じ種類や決まった組み合わせを揃えるターンのルールで、揃えたまとまりに報酬を与える。

# 設計思想

BoardGameGeek の Set Collection。1枚の強さではなく、組み合わせの完成を目的にする。細かい型は、同じ種類、違う種類を1つずつ、連続した数、指定の組み合わせ、の4つ。

# 主要機能

- 揃える数
- 重複の扱い
- 揃えたときの報酬

# パターン

- 同じ種類: 同じものを、決めた数だけ揃える。
- 違う種類を1つずつ: 異なるものを、一通り揃える。
- 連続した数: 続く数を、抜けなく揃える。
- 指定の組み合わせ: あらかじめ示された組み合わせを揃える。

# UXへの寄与

- [揃える喜び](../../ux/a69d467878e2ef3a.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [タイル配置](./tile-placement.md) の後に実装する。
