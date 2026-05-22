# Pocket-Lab: Hermes + Codex 1サイクル実行テンプレ

このファイルは、あなたの定型フローを最短で回すためのコピペ用テンプレ。

前提:
- SPEC.md が正
- USECASE.md / SEQUENCE.md / CLASS.md / TESTCASE.md を順に作る
- 不明点は必ず QandA.md に集約

## 0. 役割分担
- Hermes: 指示文生成、QandA未回答抽出、回答案生成、差分整理
- Codex CLI: 実装またはレビュー実行
- ChatGPT: QandA回答の草案生成（必要時）

## 1. ドキュメント作成フェーズ（例: USECASE -> SEQUENCE）

### 1-1. Codex実装指示（作成/更新）
以下を Codex にそのまま渡す。

あなたは Pocket-Lab の設計担当です。
入力:
- SPEC.md
- USECASE.md
- QandA.md

タスク:
1. USECASE.md を元に SEQUENCE.md を Mermaid 記法で作成/更新する。
2. SPEC.md と矛盾しそうな点、判断に迷う点は、勝手に仮定せず QandA.md に追記する。
3. QandA.md の既存回答がある項目は、回答内容を優先して反映する。

出力:
- 更新した SEQUENCE.md
- QandA.md に追加した質問一覧（箇条書き）

品質条件:
- ライフサイクル停止条件（バックグラウンド/画面離脱/回転）を必ず明示
- 測定中センサ切替時の「解除→値クリア→新規開始→取得待ち」を明示
- ホーム直接遷移時の初期センサ選択優先順位を明示

### 1-2. Codexレビュー指示
以下を Codex にそのまま渡す。

あなたは Pocket-Lab の設計レビュアーです。
入力:
- SPEC.md
- SEQUENCE.md
- QandA.md

タスク:
1. SPEC準拠性レビューを行う（不足・矛盾・曖昧さを指摘）。
2. 指摘は CRITICAL / MAJOR / MINOR で分類する。
3. 不明点は QandA.md に追記する。
4. 既にQandAで解決済みの論点は再質問しない。

出力:
- CRITICAL
- MAJOR
- MINOR
- QandA追加項目一覧

## 2. QandA回答フェーズ

### 2-1. Hermesへの依頼文（あなた -> Hermes）
この文を投げれば、Hermesが回答案を返す。

QandA.md の未回答項目だけ抽出して、
- 回答方針（短く）
- 採用回答（QandA.mdにそのまま貼れる文）
- 反映先（SPEC/USECASE/SEQUENCE/CLASS/TESTCASE）
を返して。曖昧なら A/B 案で。

### 2-2. ChatGPTへ渡す文（必要時）
あなたは Android設計レビュー支援です。
QandA.md 内の未回答質問に対して、Pocket-Lab のMVP方針を壊さない回答案を作ってください。

制約:
- SPEC.md を最上位の正とする
- MVP範囲外の提案は禁止
- 勝手な機能追加は禁止
- 回答は短く、実装判断可能な粒度

出力:
- Q-ID
- 回答本文（QandA.md貼り付け用）
- 反映先（SPEC/USECASE/SEQUENCE/CLASS/TESTCASE）

## 3. Codex CLI コマンド例

### 3-1. 対話モードで作業
codex

### 3-2. ワンショット実行（短い指示向け）
codex exec "SPEC.md と USECASE.md を読んで SEQUENCE.md を更新。不明点はQandA.mdへ"

### 3-3. レビュー（ワンショット）
codex review --base HEAD~1

## 4. 1サイクル完了条件
- QandA.md の OPEN が許容範囲まで減っている
- SEQUENCE.md が SPEC.md と矛盾しない
- CRITICAL 指摘が 0

## 5. 次サイクル移行
次は同じ型で:
- SEQUENCE.md -> CLASS.md
- CLASS.md -> TESTCASE.md
- TESTCASE.md -> 実装タスク分解（TDD）

## 6. 実装フェーズの最小ルール
- 1機能1テスト（先に失敗テスト）
- 実装後に同テストを再実行
- 小さくコミット
- 変更ごとに Codex レビュー

## 7. Hermesに毎回頼めること
- 次にCodexへ投げる指示文を作る
- QandA未回答だけ抜き出す
- 回答案を短文で整形
- 反映先と差分を一覧化
