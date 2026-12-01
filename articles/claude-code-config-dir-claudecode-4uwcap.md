---
title: "Claude Code × 複数アカウント | CLAUDE_CONFIG_DIRで仕事用と個人用を分離し、取り違えを防ぐまで"
emoji: "🔀"
type: "tech"
topics: ["claudecode", "direnv", "zsh", "cli", "ai"]
published: true
---

## 仕事のリポジトリを、個人のサブスクで動かしていませんか？

`claude` を起動して数分後、`/status` を見たら個人アカウントでログインしていた。しかも作業ディレクトリは仕事のリポジトリです。

履歴、利用枠、場合によっては組織のポリシーまで取り違えが起きます。「ログインし直せばいい」という運用は、いずれ必ずミスにつながります。

この記事では、設定ディレクトリを分離し、ディレクトリ単位でアカウントを自動で切り替え、取り違えそうなときは起動を止める仕組みを順番に作ります。所要時間は15分ほどです。

## 前提と仕組み

Claude Code は、認証情報・設定・履歴などを既定で `~/.claude` 配下に保存します。環境変数 `CLAUDE_CONFIG_DIR` を指定すると、この保存先を差し替えられます。

つまり、アカウントごとに別のディレクトリを用意し、起動時にどちらを使うかを環境変数で決めれば、アカウントは混ざりません。

動作は Claude Code のバージョンや OS(特に認証情報の保存先)で差が出る可能性があります。最後の検証ステップは必ず自分の環境で実行してください。

## Step 1: 設定ディレクトリを2つ作る

```bash
mkdir -p ~/.claude-work ~/.claude-personal
```

## Step 2: 関数で明示的に切り替える

まずは明示的に呼び分ける形から始めます。`~/.zshrc` に追記します。

```bash
# ~/.zshrc
export CLAUDE_HOME_WORK="$HOME/.claude-work"
export CLAUDE_HOME_PERSONAL="$HOME/.claude-personal"

# ANTHROPIC_API_KEY が残っているとログイン済みの認証より優先される場合があるため外す
claude-work() {
  env -u ANTHROPIC_API_KEY CLAUDE_CONFIG_DIR="$CLAUDE_HOME_WORK" command claude "$@"
}
claude-personal() {
  env -u ANTHROPIC_API_KEY CLAUDE_CONFIG_DIR="$CLAUDE_HOME_PERSONAL" command claude "$@"
}
```

`env -u ANTHROPIC_API_KEY` が地味ですが重要です。シェルに API キーが残っていると、サブスクでログインしたつもりが API 従量課金で動いていた、という事故につながります。

反映して、それぞれ初回ログインします。

```bash
source ~/.zshrc
claude-work      # 起動後 /login で仕事用アカウント
claude-personal  # 起動後 /login で個人用アカウント
```

## Step 3: direnv でディレクトリごとに自動切り替え

毎回関数名を意識するのは人間の注意力頼みです。ディレクトリに入った時点で切り替わるようにします。

```bash
brew install direnv
echo 'eval "$(direnv hook zsh)"' >> ~/.zshrc
```

仕事用リポジトリをまとめている親ディレクトリに `.envrc` を置きます。

```bash
# ~/work/.envrc
export CLAUDE_CONFIG_DIR="$HOME/.claude-work"
unset ANTHROPIC_API_KEY
```

```bash
cd ~/work && direnv allow
```

個人用も同様にします。

```bash
# ~/personal/.envrc
export CLAUDE_CONFIG_DIR="$HOME/.claude-personal"
unset ANTHROPIC_API_KEY
```

これで `~/work` 配下では、素の `claude` を実行しても仕事用ディレクトリが使われます。`direnv` は親ディレクトリの `.envrc` を配下に引き継ぐので、リポジトリごとの設定は不要です。

## Step 4: 取り違えたら起動を止めるガード

direnv の管理外(`/tmp` で作業するなど)では、環境変数が未設定のまま既定の `~/.claude` で起動してしまいます。そこで `claude` 自体をラップして検査します。

```bash
# ~/.zshrc (関数定義の後に追記)
claude() {
  local cwd="$PWD" expected=""
  case "$cwd" in
    "$HOME/work"*)     expected="$CLAUDE_HOME_WORK" ;;
    "$HOME/personal"*) expected="$CLAUDE_HOME_PERSONAL" ;;
  esac

  if [[ -n "$expected" && "$CLAUDE_CONFIG_DIR" != "$expected" ]]; then
    echo "⛔ アカウント不一致: ここでは CLAUDE_CONFIG_DIR=$expected が期待値です" >&2
    echo "   (現在: ${CLAUDE_CONFIG_DIR:-未設定})" >&2
    return 1
  fi

  if [[ -z "$expected" && -z "$CLAUDE_CONFIG_DIR" ]]; then
    echo "⚠️ 管理外ディレクトリです。claude-work か claude-personal を明示してください" >&2
    return 1
  fi

  command claude "$@"
}
```

`~/work` で `CLAUDE_CONFIG_DIR` が個人用になっていれば、起動前に止まります。管理外のディレクトリでも、どちらのアカウントで動かすかを必ず明示させます。

## Step 5: 共有したい設定だけシンボリックリンクにする

2つのディレクトリに分けると、`CLAUDE.md` やスキル、コマンド定義が別々になってしまいます。共有したいものだけを dotfiles に置き、リンクで束ねます。

```bash
mkdir -p ~/dotfiles/claude-shared
# 例: 共通のグローバル指示書とカスタムコマンド
for d in ~/.claude-work ~/.claude-personal; do
  ln -sfn ~/dotfiles/claude-shared/CLAUDE.md "$d/CLAUDE.md"
  ln -sfn ~/dotfiles/claude-shared/commands  "$d/commands"
done
```

認証情報や履歴はリンクしません。共有するのは「自分の作業の仕方」に当たるものだけに限定します。仕事側でだけ許可する設定は、仕事用ディレクトリの `settings.json` に実ファイルとして置いてください。

## Step 6: 分離できたか検証する

以下の4点を確認します。

```bash
# 1. 仕事ディレクトリで仕事アカウントか
cd ~/work/some-repo && claude   # 起動後 /status でアカウントを確認

# 2. 個人ディレクトリで個人アカウントか
cd ~/personal/side-project && claude   # /status で確認

# 3. 保存先が分かれているか
ls -la ~/.claude-work ~/.claude-personal

# 4. ガードが効くか(わざと間違える)
cd ~/work/some-repo && CLAUDE_CONFIG_DIR=$HOME/.claude-personal claude
# => ⛔ アカウント不一致 で止まれば成功
```

macOS では認証情報が Keychain に入る場合があり、バージョンによってはディレクトリ分離と挙動が異なることがあります。`/status` で表示されるアカウントが想定どおりかを、必ず自分の目で確認してください。両方のディレクトリで同じアカウントが表示されたら、そのバージョンでの認証情報の扱いを公式ドキュメントで確認し、必要なら片方を再ログインしてください。

## ハマりどころ

- **`direnv allow` を忘れる**: `.envrc` を書き換えるたびに再許可が必要です。許可していないと環境変数が反映されず、Step 4 のガードが止めてくれます。
- **API キーの混入**: CI 用のキーを `export` したままのシェルでは、`unset` が効いているかを `env | grep ANTHROPIC` で確認します。
- **サブシェルやエディタ統合**: IDE から起動したターミナルは direnv が効かないことがあります。その場合もガードが効くので、起動時に気づけます。

## まとめ

| 層 | 役割 |
|---|---|
| `CLAUDE_CONFIG_DIR` | 認証・履歴の保存先を分離する |
| direnv | ディレクトリで自動切り替えする |
| ガード関数 | 取り違えを起動前に止める |
| シンボリックリンク | 共有したい設定だけを束ねる |

注意力に頼らず、間違えようとしても止まる構成にしておくことが、複数アカウント運用では一番効きます。まずは Step 2 と Step 4 だけでも入れてみてください。

最近はエージェント向けのスキルや CLI を切り替えながら使う場面が増えていて、アカウントの分離はその前提として重要になっています。