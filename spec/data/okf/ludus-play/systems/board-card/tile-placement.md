---
type: "Ludus Gameplay System"
title: "タイル配置"
description: "タイルを隣り合うように置くターンのルールで、接続や囲いによって盤の形自体を変えていく。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-09T00:00:00+09:00"
system_id: "system:board-card:tile-placement"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

タイルを隣り合うように置くターンのルールで、接続や囲いによって盤の形自体を変えていく。

# 設計思想

BoardGameGeek の Tile Placement。決まった盤の上を動く遊びとは分け、盤がプレイ中に広がる。細かい型は、辺の種類を合わせる、領域を閉じて報酬、線の端と端をつなぐ、各自の盤へ置く、の4つ。

# 主要機能

- 隣接の条件
- 共有の盤
- 接続による報酬

# パターン

- 辺を合わせる: 接した辺の種類が、一致している必要がある。
- 領域を閉じる: 領域を閉じると、報酬になる。
- 線をつなぐ: 端と端がつながると、報酬になる。
- 自分の盤: 共有の盤ではなく、各自の盤が広がる。

# UXへの寄与

- [盤の成長](../../ux/09757f50169d8b8a.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [オープンドラフト](./open-drafting.md) の後に実装する。
