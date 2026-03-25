# SNS広告ニーズ分析スキル

SNS広告のクリエイティブ制作（主に動画広告の台本制作）で使うニーズ分析のフレームワーク。
事実DBを渡すだけで、市場分析〜価値の言語化までをAIが構造化してくれる。

## セットアップ

ターミナルで以下を実行：

```bash
git clone https://github.com/Forest-dali/needs-analysis.git
mkdir -p ~/.claude/skills/needs-analysis
cp needs-analysis/SKILL.md ~/.claude/skills/needs-analysis/SKILL.md
```

## 使い方

1. Claude Codeを開く
2. `/needs-analysis` と入力
3. 案件の事実DBを共有する（初回のみ。2回目以降は案件名を言うだけでOK）
4. AIがSTEP 1〜6を出力する
5. 根源欲求の確認を聞かれるので、自分で判断する
6. ニーズの叩き台が出る → ここから先は自分で需要・コンセプトを作る

## スキルを更新する場合

リポジトリが更新されたら、以下で最新版を反映：

```bash
cd needs-analysis
git pull
cp SKILL.md ~/.claude/skills/needs-analysis/SKILL.md
```
