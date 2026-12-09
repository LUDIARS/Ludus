---
type: "Ludus Gameplay System"
title: "路線構築"
description: "地点と地点を自分の線でつなぎ、つながったまとまりをターンのルールで評価する。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-09T00:00:00+09:00"
system_id: "system:board-card:route-building"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

地点と地点を自分の線でつなぎ、つながったまとまりをターンのルールで評価する。

# 設計思想

BoardGameGeek では Network and Route と呼ぶ。タイルの辺を合わせる遊びとは分け、地点と地点のつながりそのものを取る。Ticket to Ride は都市のあいだを自分の線で取る実例である。細かい型は、隣へ延ばす、一本でつなぐ、他人の線を通る、端で報酬、の4つ。

# 主要機能

- 地点どうしの接続
- 自分の線
- つながったまとまり

# パターン

- 隣へ延ばす: いま自分の線がある地点の隣へ、一手分だけ延ばす。
- 一本でつなぐ: 離れた二つの地点を、一回の手でつなぐ。
- 他人の線を通る: 自分の線がなくても、すでに置かれた線を通って先へ進める。
- 端で報酬: つながった線の端が、決めた地点に着くと報酬を渡す。

# UXへの寄与

- [路線の読み](../../ux/19acf14c7c8f4541.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [経済循環](./economic-circulation.md) の後に実装する。
