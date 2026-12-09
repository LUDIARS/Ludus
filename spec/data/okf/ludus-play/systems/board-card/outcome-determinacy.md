---
type: "Ludus Gameplay System"
title: "決定可能性"
description: "手を選んだ時点で、その結果がどこまで決まっているかをターンのルールで分ける。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-09T00:00:00+09:00"
system_id: "system:board-card:outcome-determinacy"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

手を選んだ時点で、その結果がどこまで決まっているかをターンのルールで分ける。

# 設計思想

Geoff Engelstein は、偶然が手の前に置かれる場合と、手の後に来る場合を分ける。Elias, Garfield, Gutschera の Characteristics of Games (2012) は、見えている条件だけで結果が決まる遊びと、隠れたものが結果を変える遊びを分ける。欲張りの緊張や、遊びの型にある偶然とは分け、ここではその手の結果がいつ確定するかを見る。細かい型は、選んだ時点で決まる、選ぶ前に偶然が置かれる、選んだ後に偶然が来る、見えていないものが変える、一部だけ先に確定する、の5つ。

# 主要機能

- 選んだ時点の決まり
- 偶然の前後
- 見えていないものの影響

# パターン

- 選んだ時点で決まる: 公開されている条件とルールだけで、その手の結果が決まる。
- 選ぶ前に偶然が置かれる: めくれた結果を見てから、次の手を選ぶ。
- 選んだ後に偶然が来る: 手を決めたあとで、賽や山の結果がその手を変える。
- 見えていないものが変える: 他人が隠しているものによって、同じ手が別の結果になる。
- 一部だけ先に確定する: 結果の一部を確定し、残りは次の偶然か次の公開まで開いたままにする。

# UXへの寄与

- [決まりの見通し](../../ux/ca1a050c6d1a046c.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [結果の返り](./result-return.md) の後に実装する。
