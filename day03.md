# Day 03：プロセス・ユーザー・パッケージ管理

> 🎯 **今日のゴール**：「動いているもの」「使う人」「入れるもの」の管理を理解する。インフラ運用で日常的に使う領域。

| 項目         | 目安                                  |
| ------------ | ------------------------------------- |
| 所要時間     | 3〜4 時間                             |
| 前提         | Day 02 が完了している                 |
| ゴール状態   | プロセス・ユーザー・apt のコマンドを理解し、cheatsheet を完成させる |
| 提出物       | この `day03.md` + `cheatsheet.md` を埋めて push |

---

## 1. プロセス管理

> 「プロセス」=「いま動いているプログラムの1つの実行単位」。インフラ運用では「アプリが落ちた」「重い」を切り分ける基本。

### ① `ps` — 現在のプロセス一覧

```bash
ps                    # 自分のシェルから起動したものだけ
ps aux                # システム上のすべてのプロセス（よく使う）
ps aux | head -5      # 上位5つだけ
```

`ps aux` の各列：

| 列      | 意味                             |
| ------- | -------------------------------- |
| USER    | 実行ユーザー                     |
| PID     | プロセスID（kill するときに使う）|
| %CPU    | CPU 使用率                       |
| %MEM    | メモリ使用率                     |
| VSZ/RSS | メモリサイズ                     |
| COMMAND | 実行されているコマンド           |

### ② `top` / `htop` — リアルタイム監視

```bash
top      # 標準。q で終了
```

```bash
sudo apt install -y htop
htop     # カラフルで見やすい。F10 か q で終了
```

> 📸 **スクショ**：`htop` の画面を `screenshots/day03-01-htop.png` で保存。

### ③ `kill` / `pkill` — プロセスを止める

```bash
# テスト用にバックグラウンドで sleep を起動
sleep 1000 &              # & をつけるとバックグラウンド実行
jobs                      # 自分が起動したジョブ一覧

# プロセス番号で kill
ps aux | grep sleep
kill <PID>                # SIGTERM（やんわり止める）
kill -9 <PID>             # SIGKILL（強制停止。最後の手段）

# 名前で kill
sleep 1000 &
pkill sleep               # 名前にマッチするものを止める
```

> ⚠️ `kill -9` はデータ保存もせずに止めるので、まず `kill <PID>` を試す。

### ④ ジョブ制御

```bash
sleep 100             # フォアグラウンドで起動
# Ctrl+Z で一時停止
jobs                  # 停止中のジョブを表示
bg                    # バックグラウンドで再開
fg                    # フォアグラウンドへ戻す
```

### ⑤ `nohup` — ログアウトしても止まらないように起動

```bash
nohup ./long-task.sh > task.log 2>&1 &
```

| 部分           | 意味                                         |
| -------------- | -------------------------------------------- |
| `nohup`        | ログアウト後も継続                           |
| `> task.log`   | 標準出力をファイルへ                         |
| `2>&1`         | 標準エラー出力も標準出力と同じ場所へ         |
| `&`            | バックグラウンド実行                         |

---

## 2. ユーザーとグループ

### ⑥ 自分の情報を見る

```bash
whoami           # 自分のユーザー名
id               # uid, gid, 所属グループ
groups           # 所属グループ一覧
```

### ⑦ ユーザーを作る

```bash
sudo adduser testuser     # 対話形式（パスワード等を聞かれる）

# 作成後、確認
cat /etc/passwd | grep testuser
```

`/etc/passwd` の各行は `:` 区切りで以下：

```
testuser:x:1001:1001:,,,:/home/testuser:/bin/bash
ユーザー名:パスワード(暗号化済):UID:GID:コメント:ホームディレクトリ:ログインシェル
```

### ⑧ パスワード変更

```bash
sudo passwd testuser     # 他のユーザーのパスワード変更
passwd                   # 自分のパスワード変更
```

### ⑨ ユーザーを別のユーザーに切り替える

```bash
su - testuser            # testuser になる
exit                     # 元のユーザーに戻る
```

### ⑩ グループ操作

```bash
sudo groupadd developers              # グループ作成
sudo usermod -aG developers testuser  # testuser を developers に追加
groups testuser                       # 確認
```

> `-aG` の `-a` は append（追加）、`-G` は補助グループ。`-a` を忘れると **既存のグループから外れる** 事故が起きるので注意。

### ⑪ ユーザー削除

```bash
sudo userdel testuser                # ユーザー削除
sudo userdel -r testuser             # ホームディレクトリも消す
```

### ⑫ sudo を使えるようにする

```bash
sudo usermod -aG sudo testuser
# これで testuser も sudo が使えるようになる
```

---

## 3. パッケージ管理（apt）

> Ubuntu / Debian 系で使う。**現場でも一番よく使う**。

### ⑬ パッケージリスト更新

```bash
sudo apt update             # リスト更新（実体は入れない）
```

### ⑭ アップグレード

```bash
sudo apt upgrade -y         # インストール済を最新版に
sudo apt full-upgrade -y    # 必要なら依存関係を変更してでも更新
```

### ⑮ インストール

```bash
sudo apt install -y nginx       # 1つ
sudo apt install -y git curl wget   # 複数まとめて
```

### ⑯ 検索・情報表示

```bash
apt search "web server"     # キーワードで検索
apt show nginx              # 詳細情報
apt list --installed        # インストール済一覧
```

### ⑰ アンインストール

```bash
sudo apt remove nginx       # 削除（設定ファイルは残す）
sudo apt purge nginx        # 設定ごと完全削除
sudo apt autoremove         # 不要になった依存パッケージを掃除
```

### ⑱ 練習：nginx を入れて、Web ページを表示する

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl status nginx       # 起動状態を確認
curl http://localhost              # ページが返ってくる！
```

> WSL2 では `localhost` で Windows 側のブラウザからもアクセスできる。
> ブラウザで `http://localhost` を開いてみる。

> 📸 **スクショ**：ブラウザで Nginx Welcome ページが表示された画面を `screenshots/day03-02-nginx.png` で保存。

確認したら止めておく：

```bash
sudo systemctl stop nginx
sudo apt remove --purge -y nginx
sudo apt autoremove -y
```

---

## 4. systemd（サービス管理）

> インフラエンジニアの **必須スキル**。

### ⑲ サービスの状態確認

```bash
systemctl status ssh        # SSH サーバーの状態
systemctl list-units --type=service       # 起動中のサービス一覧
```

### ⑳ サービスの起動・停止・再起動

```bash
sudo systemctl start nginx        # 起動
sudo systemctl stop nginx         # 停止
sudo systemctl restart nginx      # 再起動
sudo systemctl reload nginx       # 設定だけ再読み込み
```

### ㉑ 自動起動設定

```bash
sudo systemctl enable nginx       # 起動時に自動で立ち上がる
sudo systemctl disable nginx      # 自動起動を解除
```

### ㉒ ログを見る

```bash
journalctl -u nginx              # nginx のログ
journalctl -u nginx -f           # リアルタイム追従（tail -f 相当）
journalctl --since "10 min ago"  # 直近10分のログ
```

---

## 5. ネットワーク基礎（運用で必須）

### ㉓ IP アドレス・接続情報

```bash
ip addr               # 自分のIPアドレス
ip route              # ルーティング情報
hostname              # ホスト名
hostname -I           # IP アドレスだけ取得
```

### ㉔ ポートを使っているプロセスを見る

```bash
sudo ss -tlnp                # TCP のリスニングポート + プロセス
sudo netstat -tlnp           # （古いが現場でまだ使われる）

# 「80番ポートを誰が使ってる？」を調べる典型例
sudo ss -tlnp | grep ":80"
```

### ㉕ 疎通確認

```bash
ping -c 4 8.8.8.8           # 4回でやめる
curl -I https://google.com  # HTTPヘッダだけ取得
nslookup github.com         # DNS 問い合わせ
```

---

## ✅ 確認課題（Day 03）

実際にコマンドを打って、結果を貼ってください。

1. 自分のシステムで **CPU 使用率の高いプロセス TOP 3** を表示する。
2. 自分が所属しているグループをすべて列挙する。
3. `apt` でいま **インストール済のパッケージ数** を数える。
4. `nginx` を一時的にインストールして、`systemctl status` で `active (running)` を確認したスクショを貼る。

ヒント：

```bash
# 1
ps aux --sort=-%cpu | head -4   # 1行目はヘッダ

# 2
groups

# 3
apt list --installed 2>/dev/null | wc -l

# 4
sudo apt install -y nginx
systemctl status nginx
# 確認後
sudo apt remove --purge -y nginx
```

---

## 🚀 発展課題（やる気があれば）

- [ ] `crontab -e` で「毎分自分のホームに `~/heartbeat.log` を出力する」cron を設定して、5分後に止める
- [ ] `top` で `Shift+M`（メモリでソート）と `Shift+P`（CPUでソート）を覚える
- [ ] 別ユーザーを作って、そのユーザーに `sudo` を許可、ssh 鍵認証ログインまで設定してみる

---

## 📝 振り返り

```markdown
## 今日の気づき
- ps aux の見方が分かった
- systemctl がインフラの中心だと知った
- apt のフロー(update→install→purge)を体で覚えた

## つまづいたところ
- xxxxx
- yyyyy

## 明日からやること
- Day 04：bash スクリプト基礎へ
- learning-log の cheatsheet.md を整備する
```

---

## 🎉 Day 1〜3 完走おめでとう

ここまでで：

- ✅ Linux 環境（WSL）が手元にある
- ✅ 50+ のコマンドを実際に打った
- ✅ プロセス・ユーザー・パッケージ管理ができる
- ✅ GitHub に 3 日分のコミットが並んでいる

これで **「未経験ですが、ターミナルは触れます」** と胸を張って言えるレベル。
明日（Day 4）からは **動くスクリプト** を書き始める。

---

> ✏️ 編集が終わったら：
> ```bash
> cd ~/learning-log
> git add day03.md cheatsheet.md screenshots/
> git commit -m "Day 03: process/user/package management done"
> git push
> ```
