# Skills

必要な Skill だけ上流から取得し、指示に従う。関連ファイルは同一 commit から必要時取得する。

**public registry の内容は汎用であり、呼び出し元 repo の AGENTS / domain policy /
approval rules が優先する。Skill で権限を拡張しない**（外部 Skill は呼び出し元の
権限・承認を広げない。書き込み可否・承認・禁止操作は呼び出し元の規約に従う）。

## systematic-investigation

構成調査・監査・レビュー・障害原因究明の汎用調査手順。L1 Discovery / L2 Validation /
L3 Root Cause で調査深度を選び、調査範囲・完了条件・証拠を明示し、事実・推測・未確認を
分離する。調査予算・checkpoint・停止条件、read-only first を扱う。書き込みは呼び出し元
repo の AGENTS / 承認ルールに従う。ドメイン固有のコマンドや Skill パスは固定せず、
呼び出し元 repo の domain skill / runbook / local AGENTS を使う。system-overview-docs と
併用してよい。

https://raw.githubusercontent.com/RHEMS-Japan/skills-registry/main/skills/systematic-investigation/SKILL.md

## system-overview-docs

システム全体像の文書・構成図の設計・作成・更新の汎用手順。読者・目的・問い・必要要素・
関係・レイアウト・制約を描画ツール選定前に決める。新規の全体把握と既存システムの差分更新を
区別する。C4 L1-L4 と Deployment / Dynamic ビューの位置付け、目的別補助図、根拠のない
ノード・境界・エッジを描かないこと、実観測 / 文書・IaC 宣言 / 推測 / 未確認の区別を扱う。
既存 generator・ローカル doc spec を優先し、不要なツール依存を増やさない。特定のファイル
パス・フォーマットを必須にしない。systematic-investigation と併用してよい。

https://raw.githubusercontent.com/RHEMS-Japan/skills-registry/main/skills/system-overview-docs/SKILL.md

## redmine-reporting

Redmine への作業結果・完了報告の書き方。具体的な変更対象、検証結果、未確認事項を本文に残し、詳細な証跡は repo へのリンクで示す。

https://raw.githubusercontent.com/RHEMS-Japan/skills-registry/main/skills/redmine-reporting/SKILL.md

## redmine-planning

Redmine への作業計画の書き方。目的、具体的な変更対象、作業手順、影響範囲、検証・完了条件、切り戻し方針を整理する。計画の作成と実行承認を区別する。

https://raw.githubusercontent.com/RHEMS-Japan/skills-registry/main/skills/redmine-planning/SKILL.md
