---
type: "Ludus Gameplay System"
title: "エンジンビルド"
description: "卓に残したものが、後のターンでできることを増やすルールにする。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-09T00:00:00+09:00"
system_id: "system:board-card:engine-building"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

卓に残したものが、後のターンでできることを増やすルールにする。

# 設計思想

BoardGameGeek では Engine と呼ぶ。山札を組み替える遊びとは分け、卓に残したものが後の手番でできることを増やす。経済循環の交換とは分け、ここでは後でできる手が増える。細かい型は、一度だけ起きる、手番のたびに起きる、互いの組み合わせ、条件が揃うと起きる、の4つ。

# 主要機能

- 卓に残る効果
- 後の手番で増える
- 条件で起きる

# パターン

- 一度だけ起きる: 残した効果が、その手番だけ追加の手を生む。
- 手番のたびに起きる: 残しているあいだ、区切りごとに同じ効果が返る。
- 互いの組み合わせ: 残したものが二つそろうと、それぞれ単体のときより手が増える。
- 条件が揃うと起きる: 決めた条件を満たした手番だけ、追加の手が起きる。

# UXへの寄与

- [手番が太る](../../ux/840e7f832f5d5c53.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [競り](./auction.md) の後に実装する。
