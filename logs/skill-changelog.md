# Skill Changelog

## 改善レコードフォーマット

各改善は以下の構造で記録する:
- **Phase**: どのフェーズで発生したか
- **Input**: 何が入力されたか
- **Output**: 何が出力されたか
- **Issue**: 何が問題だったか（指摘内容）
- **Why**: なぜ起きたか（根本原因）
- **Fix**: 修正提案
- **Applied**: 適用済み / 未適用 / 却下
- **Approved by**: 人間の承認（日付）

## 修正適用ルール

1. 改善レコードを作成（Orchestratorが記述）
2. Why（根本原因）が特定されていなければ適用不可
3. Fixが既存のルール・原則と矛盾しないか検証
4. 人間が承認（クライアントセッション中は保留、テスト時に適用）
5. 適用後、次回テストで変更箇所を含むPassを再検証

---

## 2026-03-24: 初回品質テスト

### IMP-001: SubAgentが判断まで実行した
- **Phase**: Pass 1 (SubAgent素材収集)
- **Input**: ユーザーの状況説明
- **Output**: 課題リスト8件（クラスタリング・レイヤー分類込み）
- **Issue**: SubAgentが判断（分類・選別）まで実行した。課題の粒度がレイヤー横断で混在
- **Why**: ref-step1-challenge.mdに「収集→分類→選別」が一体で記載されており、SubAgentの責務の境界が未定義だった
- **Fix**: (1) ref fileから分類・選別を削除し収集のみに (2) SKILL.mdのPass 1をStep 1a(収集)/1b(判断)に分離 (3) SubAgent境界文を追加
- **Applied**: 適用済み
- **Approved by**: ユーザー, 2026-03-24

### IMP-002: Altitude Check不在によるクラックスの高度不足
- **Phase**: Pass 2b (Orchestratorクラックス判断)
- **Input**: SubAgentのASC評価結果
- **Output**: クラックス「暗黙知の不在を前提としたLLMスキル設計パターンの確立」（能力レイヤー）
- **Issue**: 能力レイヤーの課題がクラックスに選ばれ、事業レイヤーの戦略的問いに到達しなかった
- **Why**: ASC判定の「取り組み可能性」が「重要性」を圧倒。具体的で修正可能な課題が抽象的だが本質的な問いを押しのけた。LLMは説得力ある分析を出すが、それが「もっともらしい答え」であり「本当の答え」ではないケースを自己検出できなかった
- **Fix**: Altitude Checkを必須ゲートとしてSKILL.mdのPass 2bに追加。能力/資源レイヤーのクラックスには自動的に「前提/事業レイヤーに本質的クラックスがないか」を再検討する
- **Applied**: 適用済み
- **Approved by**: ユーザー, 2026-03-24

### IMP-003: ref filesの死んだ参照とSubAgent境界の欠如
- **Phase**: 全Pass (ref files共通)
- **Input**: Orchestratorの指示
- **Output**: SubAgentの動作（境界違反は今回はOrchestratorの明示的指示でカバーされた）
- **Issue**: ref filesが存在しないファイル(ref-diagnosis.md等)を参照していた。SubAgent境界が未定義のためOrchestratorのプロンプト指示に依存していた（再現性なし）
- **Why**: ref files作成時にファイル名が変更されたが参照が更新されなかった。SubAgent境界はSKILL.mdにのみ記載されref filesには伝搬していなかった
- **Fix**: 全ref files(ref-step1-challenge.md, ref-step2-asc.md, ref-diagnostic-tools.md, ref-action-design.md)の死んだ参照を除去し、SubAgent境界文を統一追加
- **Applied**: 適用済み
- **Approved by**: ユーザー, 2026-03-24

### IMP-004: バックトラックプロトコルの不在
- **Phase**: Pass 2→Pass 1 (フェーズ間遷移)
- **Input**: ユーザーからの新しい一次情報（性格制約、介護制約、待ちの営業スタイル）
- **Output**: 新情報をどう既存分析に統合するかのルールが存在しなかった
- **Issue**: 後続Passで新情報が出ても、既存のPass結果に戻って再評価する仕組みがなかった
- **Why**: SKILL.mdが直線的プロセス（Pass 1→2→3→4→5）として設計されており、反復・後戻りの概念が組み込まれていなかった
- **Fix**: バックトラックプロトコルをSKILL.mdに追加。発動条件3つ（新一次情報、矛盾発見、ユーザー要求）を明示
- **Applied**: 適用済み
- **Approved by**: ユーザー, 2026-03-24

### IMP-005: Pass 2でSubAgentがOrchestratorの分類を再構成
- **Phase**: Pass 2a (SubAgent ASC評価)
- **Input**: Orchestratorのレイヤー分類済み課題リスト
- **Output**: SubAgentが独自の課題リストを再構成して評価
- **Issue**: SubAgentがOrchestratorの判断結果を無視して自分の分類で作業した
- **Why**: ref-step2-asc.mdにSubAgentの責務の境界が未定義。「Orchestratorの判断結果をそのまま使え」という指示がなかった
- **Fix**: ref-step2-asc.mdにSubAgent境界文追加。SKILL.mdにSubAgent共通原則を追加
- **Applied**: 適用済み
- **Approved by**: ユーザー, 2026-03-24

### IMP-006: ref-edge-and-growth.mdのPhase番号誤りとSubAgent境界欠如
- **Phase**: Pass 2-3 (ref-edge-and-growth.md使用時)
- **Input**: 総括時のref file全件検査
- **Output**: Phase番号がPass番号と不一致、SubAgent境界文が未記載
- **Issue**: L5に「Phase 1-2」「Phase 3」と旧番号が残存。SubAgentがReadするファイルなのに境界文がなかった
- **Why**: IMP-003の修正時にref-edge-and-growth.mdが検査対象から漏れていた。当該テスト時にこのファイルがReadされたものの、深い検証は未実施だった
- **Fix**: Pass番号を修正（Phase 1-2→Pass 2-3、Phase 3→Pass 4）、SubAgent境界文を追加
- **Applied**: 適用済み
- **Approved by**: 総括検査で発見、自動適用（ユーザー承認待ち）

---

## 2026-03-25: Gemini外部監査による構造的是正

### IMP-007: 呼称の不整合と完了条件の「不可能な任務」
- **Phase**: 全Pass (SKILL.md + 全ref files)
- **Input**: Gemini外部監査による全ファイル横断検査
- **Output**: ファイル間で「Phase」「Pass」が混在。SubAgentの「完了条件」にOrchestratorの判断領域（承認等）が混入
- **Issue**: ファイル間で「Phase」「Pass」が混在。また、SubAgentの「完了条件」にOrchestratorの判断領域（承認等）が混入し、SubAgentが動けなくなるリスクがあった
- **Why**: 初期設計時に「Phase」で統一していたものが途中で「Pass」に変更されたが、全ファイルに伝搬しなかった。完了条件はプロセス全体の完了条件とSubAgentの返却責務が未分離だった
- **Fix**: 全ファイルを「Pass N」に統一。完了条件を「SubAgent返却物（Deliverables）」に改め、判断領域を削除
- **Applied**: 適用済み
- **Approved by**: ユーザー, 2026-03-25

### IMP-008: 権限なしモードにおける「政治的診断の空白」
- **Phase**: Pass 1-3 (権限なしモード)
- **Input**: Gemini外部監査による権限なしモードの論理追跡
- **Output**: 権限なし時、政治的診断なしに政治的アクションを設計させる構造的欠陥を検出
- **Issue**: 権限なし時、政治的診断なしに政治的アクションを設計させる構造的欠陥
- **Why**: 権限なしモードがPass 4の行動設計のみに実装されており、上流の診断パス（Pass 1-3）に政治的課題の収集・評価・診断の仕組みが欠如していた
- **Fix**: Pass 1での政治的課題収集、Pass 2での「権限獲得への寄与度」基準、Pass 3での「Political Paradox/Trick」診断を追加し、論理の連鎖を確立
- **Applied**: 適用済み
- **Approved by**: ユーザー, 2026-03-25

### IMP-009: 診断バイパスの封鎖と「賭けの宣言」の証跡紐付け
- **Phase**: Pass 0 + Pass 4 + Pass 5 (直行ルートと最終出力)
- **Input**: Gemini外部監査による直行ルートの診断欠如分析
- **Output**: Pass 4直行時に診断が完全にスキップされる経路と、「賭けの宣言」が根拠なき作文になるリスクを検出
- **Issue**: 行動設計（Pass 4）への直行ルートによる診断欠如。また「賭けの宣言」が根拠なき作文になるリスク
- **Why**: Pass 4直行はユーザーが診断済みの場合を想定していたが、診断の質を検証する仕組みがなかった。「賭けの宣言」は出力フォーマットの一セクションとして孤立しており、上流分析との接続が未定義だった
- **Fix**: 直行時も診断監査を強制。Pass 5において、上流（Pass 2-4）の分析結果を「賭け」の証拠として参照する強行規定を追加
- **Applied**: 適用済み
- **Approved by**: ユーザー, 2026-03-25

### IMP-010: Pass 4 の分割統治（設計・監査の分離）
- **Phase**: Pass 4 (ref-action-design.md)
- **Input**: Gemini外部監査による認知モード分析
- **Output**: 159行のref-action-design.mdが「創造的設計」と「検証チェック」の2つの認知モードを1つのSubAgentに課している構造的欠陥を検出
- **Issue**: ref-action-design.mdの肥大化による品質劣化と自己監査の形骸化
- **Why**: 設計と監査を同一SubAgentが行うと、自分で作ったものを自分でチェックする構造的欠陥が生じる。認知モードの切り替えコストがSubAgentの出力品質を劣化させていた
- **Fix**: 設計（Step 4a）と監査（Step 4b）に分離。各々の責務をref-action-design.mdとref-action-audit.mdに隔離。Step 4c（Orchestrator直接）で統合判断
- **Applied**: 適用済み
- **Approved by**: ユーザー, 2026-03-25

### IMP-011: 監査の証拠主義とAIサボタージュ対策
- **Phase**: Pass 4 Step 4b (ref-action-audit.md)
- **Input**: Gemini外部監査によるAI性能劣化リスク分析
- **Output**: 監査SubAgentが「形だけのPass」を出し、戦略になっていない欠陥を見逃すリスクを検出
- **Issue**: 性能劣化したAIが「形だけのPass」を出し、全体として戦略になっていない欠陥を見逃すリスク
- **Why**: 監査項目にPass/Fail判定はあったが、判定の根拠を設計案から引用して証明する義務がなかった。汎用ラベル（「差別化を推進」等）による思考停止を検出する仕組みも不在だった
- **Fix**: 監査レポートへの「一文引用（Quoting）」の義務化、汎用ラベルの「指名手配リスト」、およびOrchestratorの自己修正禁止と経営判断への回帰を導入
- **Applied**: 適用済み
- **Approved by**: ユーザー, 2026-03-25
