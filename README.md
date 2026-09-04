# SINS (Spinal Instability Neoplastic Score) Calculator

転移性脊椎腫瘍における脊椎不安定性を評価するための **SINS (Spinal Instability Neoplastic Score)** 計算ツールです。
臨床現場で迅速かつ直感的にスコアリングと安定性評価を行えるWebアプリケーションです。

## 概要

SINSは、転移性脊椎腫瘍患者の脊椎安定性を客観的にスコア化し、脊椎外科医へのコンサルト要否や外科的固定術の適応判断を支援するための指標です。各項目を選択することで自動的に合計点と判定を表示します。

## 評価項目 (合計 0〜18点)

1. **病変の部位 (Location)** (0〜5点)
2. **疼痛の性質 (Pain)** (0〜3点)
3. **骨病変の性状 (Bone lesion)** (1〜2点)
4. **脊椎アライメント (Radiographic spinal alignment)** (0〜4点)
5. **椎体圧壊の程度 (Vertebral body collapse)** (0〜3点)
6. **後方要素の障害 (Posterolateral involvement)** (0〜3点)

### スコア判定基準

- **0〜6点: 安定 (Stable)**  
  通常、外科的固定術の適応は低く、放射線治療や保存的加療が検討されます。
- **7〜12点: 潜在的不安定 / 境界領域 (Potentially unstable)**  
  外科的固定の適応を慎重に判断する必要があります（脊椎外科医へのコンサルト推奨）。
- **13〜18点: 不安定 (Unstable)**  
  外科的固定術などの介入が強く推奨されます。

## 機能

- 各項目のラジオボタン/セレクトボックスによる即時スコア算出
- 合計点に応じた安定性カテゴリ（安定 / 潜在的不安定 / 不安定）の自動判定表示
- モバイル・デスクトップ両対応のレスポンシブUI

## 使い方

1. リポジトリをクローンまたはダウンロードします。
2. ブラウザで `index.html` を開くだけで即座に動作します（外部サーバー不要）。
3. GitHub Pages を有効化すれば、ブラウザ上のURLから直接アクセス可能です。

## 免責事項

本ツールは医療専門家による臨床判断を補助・支援するための参考ツールです。確定診断や最終的な治療方針（手術適応等）の決定は、患者の全身状態や予後予測、主治医・脊椎外科専門医の判断のもとで行ってください。

## 参考文献

- Fisher CG, DiPaola CP, Ryken TC, et al. A novel classification system for spinal instability in neoplastic disease: an evidence-based approach and expert consensus from the Spine Oncology Study Group. *Spine (Phila Pa 1976)*. 2010;35(19):E1221-E1229.
