---
type: "Ludus Gameplay System"
title: "競り"
description: "通貨を出した額の高さと順番で、同じ権利を分けるターンのルールにする。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-09T00:00:00+09:00"
system_id: "system:board-card:auction"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

通貨を出した額の高さと順番で、同じ権利を分けるターンのルールにする。

# 設計思想

BoardGameGeek の Auction / Bidding。残っている量で公開の値段が動く流れとは分け、その場でいくら出すかを競る。細かい型は、一周で決める、上がり続ける、下がり続ける、見せずに出す、順番を競る、の5つ。

# 主要機能

- 額の高さ
- 出す順番
- 同じ権利

# パターン

- 一周で決める: 卓を一周するあいだだけ額を出し、一番高い人が権利を取る。
- 上がり続ける: 前の額より高い額だけが残り、上がらなくなったら決まる。
- 下がり続ける: 公開の額が高いところから下がり、声をかけた人がその額で取る。
- 見せずに出す: 額を同時に出し、開けてから一番高い人に決まる。
- 順番を競る: 手番の順番を、額で取り合う。

# UXへの寄与

- [額の読み合い](../../ux/2e565b0a51d29e10.md)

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

- [路線構築](./route-building.md) の後に実装する。
