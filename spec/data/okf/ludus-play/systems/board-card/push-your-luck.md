---
type: "Ludus Gameplay System"
title: "プッシュユアラック"
description: "もう一度だけ幸運を押すか、今の成果を確定して手を引くかを、失敗で蓄積が消えるターンのルールとともに選ばせる。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-09T00:00:00+09:00"
system_id: "system:board-card:push-your-luck"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

もう一度だけ幸運を押すか、今の成果を確定して手を引くかを、失敗で蓄積が消えるターンのルールとともに選ばせる。

# 設計思想

BoardGameGeek の Push Your Luck。偶然そのものではなく、偶然をどこまで押すかという決断を遊びにする。細かい型は、失敗でその場の蓄積が消える、確定して手元に残す、共有の山を押して他人にも影響する、出た目の一部を振り直す、の4つ。

# 主要機能

- 続行か確定か
- 失敗で失う蓄積
- 残して次へ渡す選択

# パターン

- 失敗で消える: 押しすぎると、その場の蓄積がなくなる。
- 確定して残す: 今の成果を手元に残して、手を引く。
- 共有の山: 自分の失敗が、他の人の蓄積にも影響する。
- 一部を振り直す: 出た結果の一部だけを、やり直す。

# UXへの寄与

- [欲張りの緊張](../../ux/b1f899c85f1241c9.md)

# ドメイン要素

- [ルールと状態](../../domains/rules-and-state.md)

# 汎用実装の判定

- **状態**: shared-logic
- **所有**: Ergo/Ars
- **判断**: 複数ジャンルで再利用しうるが、描画専用のPictorではなく上位のゲームロジック層が所有する。

# Pictor候補

- なし。視覚表現に分離できる要求が具体化した時点で再評価する。

# 実装上の前提

- [セットコレクション](./set-collection.md) の後に実装する。
