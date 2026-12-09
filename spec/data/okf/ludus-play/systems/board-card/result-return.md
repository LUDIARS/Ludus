---
type: "Ludus Gameplay System"
title: "結果の返り"
description: "一つの手の結果が、後のターンで有利や不利になって返る形をルールで分ける。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-09T00:00:00+09:00"
system_id: "system:board-card:result-return"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

一つの手の結果が、後のターンで有利や不利になって返る形をルールで分ける。

# 設計思想

Katie Salen と Eric Zimmerman の Rules of Play (2004) は、結果が次の手をさらに容易にする流れと、先頭を抑える流れを分ける。卓上では、その二つに、返る時期と、返る範囲を足して feedback の型と呼ぶ。細かい型は、先行が広がる、先行が抑えられる、その場で返る、後の区切りで返る、打った側だけに返る、卓の全員に返る、の6つ。

# 主要機能

- 広がるか抑えるか
- いつ返るか
- 誰に返るか

# パターン

- 先行が広がる: うまくいった側の次の手がさらに通りやすくなり、差が開いていく。
- 先行が抑えられる: 先に進んだ側ほど次の手が重くなり、後続が追いつきやすくなる。
- その場で返る: 手を打った直後に結果が卓へ出て、次の人がそれを見てから選ぶ。
- 後の区切りで返る: 手の結果は残し、決めた区切りまでまとめて評価する。
- 打った側だけに返る: 結果は、その手を打った側の次の手だけを変える。
- 卓の全員に返る: 誰かの結果が、卓にいる全員の次の手を同じ方向へ変える。

# UXへの寄与

- [次への返り](../../ux/d50b8dabf1177b41.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [手札の取捨](./hand-management.md) の後に実装する。
