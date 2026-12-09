---
type: "Ludus Gameplay System"
title: "エリアマジョリティ"
description: "盤上の区域ごとに、置いた駒や影響力の多さで支配を決め、多数を取った側へ報酬を与えるターンのルールにする。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-09T00:00:00+09:00"
system_id: "system:board-card:area-majority"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

盤上の区域ごとに、置いた駒や影響力の多さで支配を決め、多数を取った側へ報酬を与えるターンのルールにする。

# 設計思想

BoardGameGeek の Area Majority / Influence。日本ではエリアマジョリティと呼ばれることが多い。複数人が同じ区域に残る遊びと、独占する遊びを分けて扱う。細かい型は、最多の総取り、順位ごとの配分、過半数での支配、残っているだけで報酬、の4つ。

# 主要機能

- 区域ごとの影響力
- 多数の判定
- 報酬を渡す区切り

# パターン

- 最多の総取り: 一番多い側だけが報酬を得る。
- 順位ごとの配分: 2番目以降にも、少ない報酬がある。
- 過半数: 半分を超えたときだけ、支配が成立する。
- 残っているだけで報酬: 順位ではなく、その区域に残っていること自体が報酬になる。

# UXへの寄与

- [区域の多数](../../ux/6ba32876b2de7925.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [ワーカープレイスメント](./worker-placement.md) の後に実装する。
