# Hermes Automation Playbook for Pocket-Lab

目的:
Claude Code と Codex CLI を使う反復作業を、毎回コピペで回せる定型手順にする。

前提:
- Claude Code / Codex CLI の実行はユーザー環境で行う
- Hermes は手順生成、プロンプト生成、QandA回答文生成、成果物レビューを担当する

## 0. 1サイクルの全体像
1) Codex CLI: USECASE.md または SEQUENCE.md をレビューし、不明点を QandA.md に追記
2) Hermes: QandA.md の未回答項目を抽出し、ChatGPT に渡す回答案プロンプトを生成
3) ChatGPT: 回答案を作成
4) Hermes: 回答案を整形して QandA.md に反映しやすい形にする
5) Claude Code: 回答反映 + ドキュメント更新（例: USECASE→SEQUENCE）
6) Codex CLI: 再レビュー

## 1. Claude Code への定型指示（SEQUENCE作成）
以下を毎回そのまま使う。

あなたは Pocket-Lab の設計担当です。
以下の制約で作業してください。

入力:
- SPEC.md
- USECASE.md
- QandA.md

タスク:
1. USECASE.md を元に SEQUENCE.md を Mermaid 記法で作成/更新する。
2. SPEC.md と矛盾があれば、勝手に仮定せず QandA.md に「[QUESTION][FROM:CLAUDE]」で追記する。
3. QandA.md に既存回答がある項目はその回答を優先して反映する。
4. 出力は以下:
   - 更新した SEQUENCE.md
   - 追記した QandA.md の質問一覧（箇条書き）

品質条件:
- ライフサイクル停止条件（バックグラウンド/画面離脱/回転）を必ずシーケンスに含める
- 測定中センサ切替時の「解除→値クリア→新規開始→取得待ち」遷移を明示
- ホーム直接遷移時の初期センサ選択優先順位を明示

## 2. Codex CLI への定型指示（レビュー）
以下を毎回そのまま使う。

あなたは Pocket-Lab の設計レビュアーです。
以下の制約でレビューしてください。

入力:
- SPEC.md
- SEQUENCE.md（または USECASE.md）
- QandA.md

タスク:
1. SPEC準拠性レビューを実施（不足、矛盾、曖昧さを検出）。
2. 修正提案は「なぜ必要か（SPECの該当意図）」つきで示す。
3. 不明点は QandA.md に「[QUESTION][FROM:CODEX]」で追記する。
4. 既存QandAで解決済みの指摘は再質問しない。

出力形式:
- CRITICAL: 仕様逸脱
- MAJOR: 設計欠落
- MINOR: 明確化提案
- QandA 追加項目一覧

## 3. Hermes に投げる定型依頼（QandA回答生成）
Hermes への依頼テンプレート:

「QandA.md の未回答質問だけ抽出して、
- 回答方針（短く）
- 採用回答（そのまま貼れる文）
- SPEC/USECASE/SEQUENCEへ反映すべき差分
を返して。曖昧なら選択肢A/Bで返して」

## 4. ChatGPT へ渡す定型プロンプト
以下を ChatGPT に渡す。

あなたは Android 設計レビュー支援です。
QandA.md 内の未回答質問に対して、Pocket-Lab の方針を壊さない回答案を作ってください。

制約:
- SPEC.md を最上位の正とする
- MVP 範囲外の提案は禁止
- 勝手な機能追加は禁止
- 回答は短く、実装判断可能な粒度

出力:
- Q-ID
- 回答本文（QandA.md 貼り付け用）
- 反映先（SPEC / USECASE / SEQUENCE / CLASS / TESTCASE）

## 5. QandA.md の運用ルール
- 質問プレフィックス:
  - [QUESTION][FROM:CLAUDE]
  - [QUESTION][FROM:CODEX]
- 回答プレフィックス:
  - [ANSWER][OWNER:PRODUCT]
- 状態:
  - OPEN / ANSWERED / APPLIED
- 1質問1論点。複数論点は分割。

## 6. 1サイクル完了条件
- 新規 OPEN 質問が 0 または許容範囲
- SEQUENCE.md が SPEC と矛盾しない
- Codex レビューの CRITICAL が 0

## 7. Hermes に今後任せると速いこと
- 毎サイクルのプロンプト生成（Claude/Codex向け）
- QandA 未回答抽出と回答ドラフト
- 差分サマリ（何が確定し、何が未決か）
- 次に実行する1コマンド相当の指示文作成
