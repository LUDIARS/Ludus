---
type: "Ludus Gameplay System"
title: "経済循環"
description: "通貨や品が、ターンの中で出て、戻り、別の種類へ変わる循環をルールにする。"
tags:
  - "ludus"
  - "gameplay-system"
  - "board-card"
  - "shared-logic"
timestamp: "2026-12-09T00:00:00+09:00"
system_id: "system:board-card:economic-circulation"
genre_id: "genre:board-card"
implementation_status: "shared-logic"
implementation_owner: "Ergo/Ars"
assessment_basis: "rule-based-v1; manual review required before implementation"
---

# 目的

通貨や品が、ターンの中で出て、戻り、別の種類へ変わる循環をルールにする。

# 設計思想

卓上では、払った通貨が共通の置き場へ戻る閉じた流れと、払ったものが戻らず外から新しいものが足される開いた流れがある。Friedemann Friese の Power Grid と Martin Wallace の Brass は、市場に残っている量で次に払う値段が動く実例である。細かい型は、卓の中を回る、使ったら消える、区切りごとに入る、維持のために払う、別のものへ変える、残量で値段が動く、の6つ。

# 主要機能

- 閉じた循環
- 開いた出入り
- 区切りの出入り
- 種類の変換

# パターン

- 卓の中を回る: 払った通貨が共通の置き場へ戻り、また誰かの手に入る。
- 使ったら消える: 払ったものは卓に戻らず、外から新しいものが足される。
- 区切りごとに入る: 一区切りの終わりに、決まった量の通貨が入る。
- 維持のために払う: 残しているものを置き続けるため、区切りごとに通貨を払う。
- 別のものへ変える: 持っているものを、別の種類の品へ交換する。
- 残量で値段が動く: 公開の置き場に残っている量で、次に払う量が変わる。

# UXへの寄与

- [出入りの見通し](../../ux/b13985bb6712539a.md)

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

- [遊びの型](./play-forms.md) の後に実装する。
