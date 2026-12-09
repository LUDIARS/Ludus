---
type: "Ludus Gameplay System"
title: "ワーカープレイスメント"
description: "ターンごとに限られた駒を効果のある場所へ置き、置いた場所の効果を得て、同じ場所を先に取られる競争を作る。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-09T00:00:00+09:00"
system_id: "system:board-card:worker-placement"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

ターンごとに限られた駒を効果のある場所へ置き、置いた場所の効果を得て、同じ場所を先に取られる競争を作る。

# 設計思想

BoardGameGeek の Worker Placement。1つの場所に置ける数が限られ、欲しい効果は早い者勝ちになる。所持が増えるほどできることは増える。細かい型は、独占枠、定員までの共有枠、一区切りで駒が戻る、支払いで枠が増える、の4つ。

# 主要機能

- 駒の所持数
- 場所ごとの収容数
- 配置で得る効果

# パターン

- 独占枠: 1人しか置けない場所。
- 共有枠: 定員まで複数人置ける場所。
- 一区切りで戻る: 区切りの終わりに、駒が手に戻る。
- 枠を増やす: 支払いによって、新しい場所が開く。

# UXへの寄与

- [効果の取り合い](../../ux/8bdd462cc645af8b.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [離散的な行動選択](./action-selection.md) の後に実装する。
