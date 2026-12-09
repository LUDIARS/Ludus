---
type: "Ludus Gameplay System"
title: "手札の取捨"
description: "持てる数に上限がある手札から、残すもの、出すもの、捨てるものをターンのルールで選ばせる。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-09T00:00:00+09:00"
system_id: "system:board-card:hand-management"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

持てる数に上限がある手札から、残すもの、出すもの、捨てるものをターンのルールで選ばせる。

# 設計思想

手札や盤面や山札の置き場所を追う状態管理とは分け、どれを残しどれを手放すかを決断にする。BoardGameGeek の Hand Management。細かい型は、残す、出す、捨てる、上限を超えた分を手放す、の4つ。

# 主要機能

- 持てる上限
- 残すか出すか
- 捨てて手放す

# パターン

- 残す: 今は出さず、次の手番まで持っておく。
- 出す: 持っているものの効果を、この手番で解決する。
- 捨てる: 効果を得ずに、手札から手放す。
- 上限を超えた分を手放す: 持てる数を超えたとき、超えた分を自分で選んで手放す。

# UXへの寄与

- [手放す決断](../../ux/9679dab0732e939e.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [エンジンビルド](./engine-building.md) の後に実装する。
