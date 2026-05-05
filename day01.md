# Day 01：環境構築（WSL2 + Ubuntu + GitHub）

> 🎯 **今日のゴール**：Windows 上に Linux 環境（Ubuntu）を整え、GitHub に学習記録の最初のコミットをする。

| 項目       | 目安                                              |
| ---------- | ------------------------------------------------- |
| 所要時間   | 3〜4 時間                                         |
| 前提       | Windows 10/11、管理者権限を持つアカウント         |
| ゴール状態 | `git push` で最初のコミットが GitHub に反映される |
| 提出物     | この `day01.md` を埋めて push                     |

---

## ステップ全体像

```
1. WSL2 + Ubuntu インストール（30分）
2. 初期セットアップ（ユーザー作成・パッケージ更新）（30分）
3. Windows Terminal を入れる（10分）
4. VS Code + Remote-WSL を入れる（20分）
5. Git の初期設定（20分）
6. GitHub アカウント + SSH 鍵を登録（30分）
7. learning-log リポジトリを作って最初の push（30分）
```

---

## 1. WSL2 + Ubuntu のインストール

### 1-1. PowerShell を「管理者として実行」で開く

スタートメニュー → "PowerShell" と入力 → 右クリック → **管理者として実行**。

### 1-2. インストールコマンドを 1 行打つ

```powershell
wsl --install
```

これだけで、WSL2 と Ubuntu の最新版が一括導入される。完了したら **PCを再起動**。

### 1-3. 再起動後、Ubuntu が自動起動する

スタートメニューで「Ubuntu」と検索しても起動できる。

初回起動時、ユーザー名とパスワードを聞かれる：

```
Enter new UNIX username: kenta        ← 半角小文字、Windowsとは別物でOK
New password:           ********      ← 入力中は何も表示されないが正常
Retype new password:    ********
```

> ⚠️ **つまづきポイント**：
>
> - パスワードが何も表示されないのは仕様。打ったまま Enter で OK。
> - Windows のパスワードと同じにする必要はない（むしろ違うものを推奨）。

### 1-4. 動作確認

Ubuntu のターミナル（プロンプトが `kenta@PCNAME:~$` のような形）で以下を実行：

```bash
lsb_release -a
```

期待される出力：

```
Distributor ID:	Ubuntu
Description:	Ubuntu 22.04.x LTS
Release:	22.04
Codename:	jammy
```

> 📸 **スクショを撮る**：上記出力を `screenshots/day01-01-wsl-version.png` で保存。

---

## 2. 初期セットアップ

### 2-1. パッケージリストを最新化

```bash
sudo apt update
```

`sudo` は「管理者権限で実行」、`apt` はパッケージ管理ツール。
最初は WSL のユーザー作成時に決めたパスワードを聞かれる。

### 2-2. インストール済パッケージを最新版に

```bash
sudo apt upgrade -y
```

`-y` は「すべて Yes と答える」オプション。
3〜10 分かかることがあるので、別のことをしながら待つ。

### 2-3. よく使うツールを入れる

```bash
sudo apt install -y git curl wget vim tree unzip
```

| ツール | 用途                           |
| ------ | ------------------------------ |
| git    | バージョン管理                 |
| curl   | HTTP リクエスト送信            |
| wget   | ファイルダウンロード           |
| vim    | ターミナル上のテキストエディタ |
| tree   | ディレクトリ構造をツリー表示   |
| unzip  | zip ファイル展開               |

---

## 3. Windows Terminal を入れる

Microsoft Store で **「Windows Terminal」** を検索してインストール。
（Windows 11 は最初から入っていることが多い）

起動 → 上部の `▽` → **設定** → デフォルトプロファイルを **Ubuntu** に変更。

これで、Windows Terminal を開くと自動で Ubuntu のシェルが立ち上がる。

> 📸 **スクショを撮る**：Windows Terminal を起動して Ubuntu が立ち上がっている画面 → `screenshots/day01-02-terminal.png`

---

## 4. VS Code + Remote-WSL 拡張

### 4-1. VS Code を Windows 側にインストール

[https://code.visualstudio.com/](https://code.visualstudio.com/) からダウンロード（**WSL の中ではなく Windows 側に入れる**）。

### 4-2. Remote-WSL 拡張を入れる

VS Code 起動 → 左の四角アイコン（拡張機能）→ "WSL" で検索 → **WSL** by Microsoft をインストール。

### 4-3. WSL 側からファイルを開いてみる

Ubuntu のターミナルで：

```bash
cd ~          # ホームディレクトリへ
mkdir test    # testフォルダを作る
cd test
echo "hello from WSL" > hello.txt
code .        # ← VS Code を WSL モードで開く
```

VS Code の左下に **「WSL: Ubuntu」** と緑色で表示されていれば成功。

---

## 5. Git の初期設定

```bash
git config --global user.name "けんた"
git config --global user.email "kenken081220@gmail.com"
git config --global init.defaultBranch main
git config --global core.editor "vim"
```

確認：

```bash
git config --list | grep user
```

期待される出力：

```
user.name=けんた
user.email=kenken081220@gmail.com
```

---

## 6. GitHub アカウント + SSH 鍵

### 6-1. GitHub アカウントを作る（Web）

[https://github.com](https://github.com) にアクセスしてサインアップ。
ユーザー名は職務にも使うので、シンプルなものにする（例：`kenta-dev`）。

### 6-2. SSH 鍵を生成

```bash
ssh-keygen -t ed25519 -C "kenken081220@gmail.com"
```

3 回 Enter で OK（パスフレーズはとりあえず空）。
これで `~/.ssh/id_ed25519`（秘密鍵）と `~/.ssh/id_ed25519.pub`（公開鍵）ができる。

### 6-3. 公開鍵を表示してコピー

```bash
cat ~/.ssh/id_ed25519.pub
```

`ssh-ed25519 AAAA... kenken081220@gmail.com` と表示されるので、**全部** コピー。

### 6-4. GitHub に登録

GitHub Web → 右上のアバター → **Settings** → **SSH and GPG keys** → **New SSH key** → 鍵を貼り付けて保存。

### 6-5. 接続テスト

```bash
ssh -T git@github.com
```

期待される出力：

```
Hi <あなたのユーザー名>! You've successfully authenticated, but GitHub does not provide shell access.
```

> ⚠️ **つまづきポイント**：
> 初回は `Are you sure you want to continue connecting (yes/no)?` と聞かれる → `yes` と打って Enter。

---

## 7. learning-log リポジトリを作って最初の push

### 7-1. GitHub 側でリポジトリを作る

GitHub Web → 右上の `+` → **New repository**。

- Repository name: `learning-log`
- Public（公開）にする（面談で見せるため）
- README は **作らない**（ローカルから push するため）
- **Create repository**

### 7-2. ローカルに学習用フォルダを作る

```bash
cd ~
mkdir learning-log
cd learning-log
```

### 7-3. このファイル（README.md と day01.md）をコピーする

VS Code で `learning-log` フォルダを開き（`code .`）、配布された `README.md` と `day01.md` を **コピペで配置**。

実行例：

```bash
# 空ファイルを先に作る
touch README.md day01.md cheatsheet.md
mkdir screenshots
```

VS Code 上で内容を貼り付ける。

### 7-4. 最初のコミット

```bash
git init
git add .
git commit -m "Day 01: WSL + GitHub setup done"
git branch -M main
git remote add origin git@github.com:<あなたのユーザー名>/learning-log.git
git push -u origin main
```

> ⚠️ `<あなたのユーザー名>` は自分の GitHub ID に置き換える。

ブラウザで `https://github.com/<あなたのユーザー名>/learning-log` を開いて、ファイルが反映されていれば **🎉 完了**。

---

## ✅ 確認課題（Day 01）

以下の質問に **自分の言葉で** 答えて、この `day01.md` の末尾に追記してください。

1. WSL とは何か、3行以内で説明せよ。
2. `sudo apt update` と `sudo apt upgrade` の違いは？
3. SSH 鍵認証の「公開鍵」と「秘密鍵」の役割は？
4. なぜパスワード認証より SSH 鍵認証の方が安全なのか？

回答例（あくまで例。**自分の言葉で書き直すこと**）：

```markdown
## 確認課題の回答

### Q1. WSL とは

Windows 上で Linux カーネル（の軽量VM）を動かす仕組み。本物の Ubuntu が
動かせて、Windows とファイルを共有できる。

### Q2. update と upgrade の違い

update はパッケージ「リスト」を最新化するだけ。upgrade が実際にパッケージ
そのものを最新版に置き換える。両方セットで使う。

### Q3. 公開鍵と秘密鍵

公開鍵：相手（GitHub）に渡しても問題ないもの。錠前のイメージ。
秘密鍵：自分のPCにだけ置く、絶対に渡さないもの。鍵そのもの。

### Q4. パスワードより安全な理由

パスワードは破られたら誰でもログインできるが、秘密鍵が手元にないとログイン
できないので、漏洩リスクが激減する。
```

---

## 🚀 発展課題（やる気があれば）

- [ ] `~/.bashrc` を編集して、プロンプトに色を付けてみる
- [ ] `git log --oneline` で自分のコミット履歴を眺める
- [ ] GitHub の自分のプロフィールに `learning-log` をピン留めする

---

## 📝 振り返り（自由記述）

```markdown
## 今日の気づき

- WSL のインストールが思ったより簡単だった
- パスワードが見えないのは焦った
- SSH 鍵の仕組みが少し理解できた

## つまづいたところ

- xxxxxxxxx
- yyyyyyyyy

## 明日やること

- Day 02：基本コマンド30本
```

---

> ✏️ 編集が終わったら：
>
> ```bash
> git add day01.md screenshots/
> git commit -m "Day 01: complete - WSL setup & GitHub push"
> git push
> ```
