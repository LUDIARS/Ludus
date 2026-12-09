---
type: "Ludus Gameplay System"
title: "離散的な行動選択"
description: "ターンを、全部の駒を動かしてから戦う流れではなく、用意された候補から1つから3つを選んで解決する区切りにする。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-09T00:00:00+09:00"
system_id: "system:board-card:action-selection"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

ターンを、全部の駒を動かしてから戦う流れではなく、用意された候補から1つから3つを選んで解決する区切りにする。

# 設計思想

ウォーゲーム設計者 Clint Warren-Davey の公開談（2026-01）では、4から8種の候補から1つから3個を選び、1行動をおおよそ30秒で解決する形にすると、初めての人にもターンを説明できる。細かい型は、持ち点の分配、1種類だけ、先に手順を並べる、全員が同時に選ぶ、の4つ。

# 主要機能

- 1ターンで選ぶ行動数
- 選べる行動の種類
- 行動ごとの解決

# パターン

- 持ち点の分配: 限られた回数を、複数の行動へ分ける。
- 1種類だけ: そのターンは1つの行動だけを行う。
- 先に手順を並べる: 実行の前に、数手の順番を決めておく。
- 全員が同時に選ぶ: 隠してから、同時に公開する。

# UXへの寄与

- [決断の区切り](../../ux/5c8ee91cc2ae11c8.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [対局セッションと保存](./match-session.md) の後に実装する。
