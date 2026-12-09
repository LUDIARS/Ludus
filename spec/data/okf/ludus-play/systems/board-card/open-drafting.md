---
type: "Ludus Gameplay System"
title: "オープンドラフト"
description: "公開された候補の束から1つを選び、残りを隣へ回すターンのルールで、選ぶ順番そのものを読み合いにする。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-09T00:00:00+09:00"
system_id: "system:board-card:open-drafting"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

公開された候補の束から1つを選び、残りを隣へ回すターンのルールで、選ぶ順番そのものを読み合いにする。

# 設計思想

BoardGameGeek の Open Drafting と Card Drafting。すでに持っているものの管理とは別に、選ぶ過程を遊びにする。細かい型は、残りを隣へ回す、一周ごとに向きを返す、中央の列から取る、選ばれなかったものを捨てる、の4つ。

# 主要機能

- 公開された候補
- 1回に選ぶ数
- 回す方向

# パターン

- 隣へ回す: 選んだ残りを、次の人へ渡す。
- 向きを返す: 一周ごとに、回す方向が逆になる。
- 中央の列: 全員が、同じ公開された列から取る。
- 残りを捨てる: 選ばれなかった候補は、その場で消える。

# UXへの寄与

- [選択の順番](../../ux/2ab4633d32be4d42.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [エリアマジョリティ](./area-majority.md) の後に実装する。
