---
type: "Ludus Gameplay System"
title: "市場"
description: "公開の置き場に残る量で、次に払う通貨の量が変わるターンのルールにする。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-10T00:00:00+09:00"
system_id: "system:board-card:market"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

公開の置き場に残る量で、次に払う通貨の量が変わるターンのルールにする。

# 設計思想

Friedemann Friese の Power Grid と Martin Wallace の Brass は、置き場の残量で次に払う量が動く実例である。BoardGameGeek の Market。細かい型は、残量で値段が動く、払ったものが置き場へ戻る、払ったものが卓から消える、の3つ。

# 主要機能

- 残量
- 次に払う量
- 戻る
- 消える
- 残量で値段が動く
- 払ったものが置き場へ戻る
- 払ったものが卓から消える

# パターン

- 残量で値段が動く: 公開の置き場に残っている量で、次に払う量が変わる。
- 払ったものが置き場へ戻る: 払った通貨が共通の置き場へ戻り、また誰かの手に入る。
- 払ったものが卓から消える: 払ったものは卓に戻らず、外から新しいものが足される。

# UXへの寄与

- [値段の見通し](../../ux/6f50701abc5fd376.md)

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

- [収入](./income.md) の後に実装する。
