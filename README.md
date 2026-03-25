# Crux Strategy Skill / 戦略の要諦スキル

リチャード・ルメルト著「The Crux: How Leaders Become Strategists」（邦題：戦略の要諦）の方法論に基づき、戦略の立案・診断を行う Claude Code スキル。

単なるフレームワーク解説ではなく、ルメルトの思考プロセスを実際に適用し、課題の診断からクラックス（最重要ポイント）の特定、具体的な行動設計までを一貫して実行する。

---

## 概要

このスキルは、戦略立案を5つのPass（段階）に分割し、Orchestrator（メインのClaude）とSubAgent（各Passで生成されるClaude）の協調で実行する。各Passには明確な完了条件があり、条件を満たすまで次に進まない。

### 5パスアーキテクチャ

| Pass | 名称 | 担当 | 内容 |
|------|------|------|------|
| 0 | セッション開始 | Orchestrator | 入力の拒絶判定、権限確認、エントリーポイント判定 |
| 1 | 課題収集 | SubAgent + Orchestrator | 課題の網羅的収集（SubAgent）、レイヤー分類・構造化（Orchestrator） |
| 2 | ASC評価 + クラックス発見 | SubAgent + Orchestrator | 取り組み可能性の評価・障害深掘り（SubAgent）、クラックス最終選定（Orchestrator） |
| 3 | 診断深化 | SubAgent | Core Paradox定義、レバレッジ・ポイント特定、異分野アナロジー探索 |
| 4 | 行動設計 + 監査 | SubAgent x2 + Orchestrator | 行動設計（SubAgent）、監査（別SubAgent）、統合判断（Orchestrator） |
| 5 | 最終組み立て | Orchestrator | 全結果を出力フォーマットに統合し提示 |

SubAgentは素材の収集・分析を担い、Orchestratorが判断・選別・最終決定を行う。この分離により、戦略の定義や拒絶基準がSubAgentに漏れて歪むことを防ぐ。

セッション完了後は Post-Session Review により、セッションログの記録と改善分析の委譲が行われ、スキル自体が漸進的に改善される。

---

## インストール

Claude Code のスキルディレクトリにコピーする。

```bash
# スキルディレクトリが存在しない場合は作成
mkdir -p ~/.claude/skills/

# crux-strategy ディレクトリごとコピー
cp -r /path/to/crux-strategy ~/.claude/skills/crux-strategy
```

`~/.claude/skills/crux-strategy/SKILL.md` が存在していれば、Claude Code がスキルとして認識する。

---

## 使い方

以下のようなプロンプトで発火する。

**戦略の新規立案**:
- 「戦略を作りたい」
- 「事業の方向性が分からない」
- 「課題が多すぎてどこから手をつければいいか」
- 「目標は決まっているが戦略が作れない」

**既存戦略のレビュー**:
- 「戦略の評価・批評をしてほしい」
- 「事業計画のレビューをしたい」
- 「この戦略の問題点を指摘してほしい」

**競争・成長の課題**:
- 「競合に負けている」
- 「成長が止まった」
- 「組織が機能不全」

### 具体例

```
個人開発でSaaSを作っていますが、ユーザー獲得が停滞しています。
技術には自信がありますが、マーケティングと営業が弱く、
どこにリソースを集中すべきか分かりません。戦略を一緒に考えてください。
```

スキルが発火すると、Pass 0 の拒絶判定・権限確認から順に進行する。各Passでユーザーへの質問・確認が入るため、対話的に進む。

---

## ディレクトリ構成

```
crux-strategy/
  SKILL.md              # スキル定義本体（Orchestratorが参照）
  README.md             # このファイル
  workflows/            # SubAgentが各Passで読む手順書
    step1-challenge.md  #   Pass 1: 課題収集
    step2-asc.md        #   Pass 2: ASC評価
    diagnostic-tools.md #   Pass 3: 診断深化
    action-design.md    #   Pass 4a: 行動設計
    action-audit.md     #   Pass 4b: 行動監査
    skill-improvement.md #  Post-Session: 改善分析
  references/           # 補助的に参照する素材
    edge-and-growth.md  #   競争優位・成長に関する参照資料
    output-format.md    #   Pass 5の出力フォーマット定義
    process-log.md      #   SubAgentプロセスログのテンプレート
  examples/             # 実例
    examples.md         #   出力例
  logs/                 # セッションログ・改善レコード
    skill-changelog.md  #   改善レコード（IMP-XXX）
    CHANGELOG.md        #   変更履歴
```
