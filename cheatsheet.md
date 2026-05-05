# Linux コマンド Cheat Sheet

> 自分用の早見表。Day 1〜3 で実際に使ったコマンドのみ。
> 現場でも開きながら使えるレベルを目指す。

---

## 🗂️ ファイル・ディレクトリ

| コマンド            | 用途                       | 実例                         |
| ------------------- | -------------------------- | ---------------------------- |
| `pwd`               | 現在のディレクトリ表示     | `pwd`                        |
| `ls -la`            | 隠しファイル含めて詳細表示 | `ls -la /etc`                |
| `ls -lh`            | サイズを読みやすい単位で   | `ls -lh ~/Downloads`         |
| `cd <path>`         | ディレクトリ移動           | `cd ~/projects`              |
| `cd ..`             | 1つ上へ                    | `cd ..`                      |
| `cd -`              | 直前の場所へ               | `cd -`                       |
| `mkdir -p a/b/c`    | 階層ごと作成               | `mkdir -p src/components/ui` |
| `rmdir`             | 空ディレクトリ削除         | `rmdir empty/`               |
| `touch <file>`      | 空ファイル作成             | `touch app.log`              |
| `cp <src> <dst>`    | コピー                     | `cp a.txt b.txt`             |
| `cp -r <src> <dst>` | ディレクトリごとコピー     | `cp -r src/ backup/`         |
| `mv <src> <dst>`    | 移動・リネーム             | `mv old.txt new.txt`         |
| `rm <file>`         | 削除（戻せない！）         | `rm tmp.log`                 |
| `rm -r <dir>`       | ディレクトリ削除           | `rm -r outdated/`            |
| `rm -i <file>`      | 削除確認あり（推奨）       | `rm -i important.txt`        |

---

## 📖 閲覧

| コマンド      | 用途                    | 実例                      |
| ------------- | ----------------------- | ------------------------- |
| `cat <file>`  | 全表示                  | `cat /etc/os-release`     |
| `less <file>` | ページャ閲覧 (q で終了) | `less /var/log/syslog`    |
| `head -n 5`   | 先頭5行                 | `head -n 5 access.log`    |
| `tail -n 5`   | 末尾5行                 | `tail -n 5 error.log`     |
| `tail -f`     | リアルタイム追従        | `tail -f /var/log/syslog` |
| `wc -l`       | 行数カウント            | `wc -l /etc/passwd`       |
| `nano <file>` | 初心者向けエディタ      | `nano memo.txt`           |
| `vim <file>`  | 上級者向けエディタ      | `vim config.yml`          |

---

## 🔍 検索

| コマンド               | 用途               | 実例                         |
| ---------------------- | ------------------ | ---------------------------- |
| `find . -name "*.txt"` | 名前で検索         | `find . -name "*.log"`       |
| `find . -mtime -1`     | 24時間以内に変更   | `find /var/log -mtime -1`    |
| `find . -size +1M`     | 1MB より大きい     | `find /home -size +100M`     |
| `grep "word" file`     | ファイル内検索     | `grep "ERROR" app.log`       |
| `grep -i`              | 大小区別なし       | `grep -i "error" app.log`    |
| `grep -r`              | 再帰的に           | `grep -r "TODO" .`           |
| `grep -n`              | 行番号付き         | `grep -n "main" *.py`        |
| `grep -v "exclude"`    | マッチしない行     | `grep -v "comment" file.txt` |
| `which <cmd>`          | コマンドの実体パス | `which python3`              |
| `man <cmd>`            | マニュアル         | `man ls`                     |

---

## 🔗 パイプ・リダイレクト

| 記号   | 用途                           | 実例                        |
| ------ | ------------------------------ | --------------------------- |
| `\|`   | 前の出力を次のコマンドへ       | `ls -la \| grep ".txt"`     |
| `>`    | 上書き保存                     | `ls > listing.txt`          |
| `>>`   | 追記                           | `date >> log.txt`           |
| `<`    | ファイルを標準入力に           | `wc -l < file.txt`          |
| `2>`   | 標準エラー出力をファイルへ     | `cmd 2> error.log`          |
| `2>&1` | エラーも標準出力と同じ場所へ   | `cmd > all.log 2>&1`        |
| `tee`  | 画面表示しつつファイルにも保存 | `ls -la \| tee listing.txt` |

---

## 🔐 権限

| コマンド           | 用途                     | 実例                            |
| ------------------ | ------------------------ | ------------------------------- |
| `ls -l`            | 権限表示                 | `ls -l file.sh`                 |
| `chmod +x <file>`  | 実行権限付与             | `chmod +x deploy.sh`            |
| `chmod 755 <file>` | rwxr-xr-x                | `chmod 755 server.sh`           |
| `chmod 644 <file>` | rw-r--r-- (一般的)       | `chmod 644 config.txt`          |
| `chmod 600 <file>` | rw------- (秘密ファイル) | `chmod 600 ~/.ssh/id_ed25519`   |
| `chown user:group` | 所有者変更               | `sudo chown root:root /etc/cfg` |
| `sudo <cmd>`       | 管理者権限で1コマンド    | `sudo apt update`               |

### 数値早見

```
r=4  w=2  x=1
755 = rwxr-xr-x
644 = rw-r--r--
600 = rw-------
700 = rwx------
```

---

## 🔄 プロセス

| コマンド              | 用途                 | 実例                              |
| --------------------- | -------------------- | --------------------------------- |
| `ps aux`              | 全プロセス表示       | `ps aux \| grep nginx`            |
| `ps aux --sort=-%cpu` | CPU順にソート        | `ps aux --sort=-%cpu \| head`     |
| `top`                 | リアルタイム監視     | `top` (q で終了)                  |
| `htop`                | カラフル top         | `htop` (F10 で終了)               |
| `kill <PID>`          | やんわり停止         | `kill 1234`                       |
| `kill -9 <PID>`       | 強制停止             | `kill -9 1234`                    |
| `pkill <name>`        | 名前で停止           | `pkill firefox`                   |
| `&` (末尾)            | バックグラウンド実行 | `./long.sh &`                     |
| `jobs`                | 自分のジョブ一覧     | `jobs`                            |
| `fg` / `bg`           | 前面 / 背面に移す    | `fg %1`                           |
| `nohup ... &`         | ログアウトしても続く | `nohup ./run.sh > out.log 2>&1 &` |

---

## 👥 ユーザー

| コマンド                          | 用途             | 実例                          |
| --------------------------------- | ---------------- | ----------------------------- |
| `whoami`                          | 自分のユーザー名 | `whoami`                      |
| `id`                              | uid/gid/グループ | `id`                          |
| `groups`                          | 所属グループ     | `groups`                      |
| `sudo adduser <user>`             | ユーザー作成     | `sudo adduser alice`          |
| `sudo userdel -r <user>`          | ホームごと削除   | `sudo userdel -r alice`       |
| `sudo passwd <user>`              | パスワード変更   | `sudo passwd alice`           |
| `su - <user>`                     | 他ユーザーに切替 | `su - alice`                  |
| `sudo usermod -aG <group> <user>` | グループ追加     | `sudo usermod -aG sudo alice` |

---

## 📦 パッケージ管理（apt / Ubuntu）

| コマンド                     | 用途                     |
| ---------------------------- | ------------------------ |
| `sudo apt update`            | パッケージ一覧更新       |
| `sudo apt upgrade -y`        | インストール済を最新版に |
| `sudo apt install -y <name>` | インストール             |
| `sudo apt remove <name>`     | 削除（設定残す）         |
| `sudo apt purge <name>`      | 完全削除                 |
| `sudo apt autoremove`        | 不要な依存を掃除         |
| `apt search <keyword>`       | 検索                     |
| `apt show <name>`            | 詳細表示                 |
| `apt list --installed`       | インストール済一覧       |

---

## 🔧 systemd（サービス管理）

| コマンド                       | 用途             |
| ------------------------------ | ---------------- |
| `systemctl status <svc>`       | 状態確認         |
| `sudo systemctl start <svc>`   | 起動             |
| `sudo systemctl stop <svc>`    | 停止             |
| `sudo systemctl restart <svc>` | 再起動           |
| `sudo systemctl reload <svc>`  | 設定再読み込み   |
| `sudo systemctl enable <svc>`  | 自動起動ON       |
| `sudo systemctl disable <svc>` | 自動起動OFF      |
| `journalctl -u <svc>`          | サービスログ     |
| `journalctl -u <svc> -f`       | リアルタイムログ |

---

## 🌐 ネットワーク

| コマンド                   | 用途                        |
| -------------------------- | --------------------------- |
| `ip addr`                  | IP アドレス表示             |
| `ip route`                 | ルーティング情報            |
| `hostname` / `hostname -I` | ホスト名 / IP のみ          |
| `sudo ss -tlnp`            | リスニングポート + プロセス |
| `ping -c 4 <host>`         | 疎通確認（4回で終了）       |
| `curl -I <url>`            | HTTP ヘッダだけ取得         |
| `curl -O <url>`            | ファイルダウンロード        |
| `wget <url>`               | ファイルダウンロード        |
| `nslookup <domain>`        | DNS 問い合わせ              |

---

## 💾 ディスク・サイズ

| コマンド       | 用途                     |
| -------------- | ------------------------ |
| `df -h`        | ディスク使用量           |
| `du -sh <dir>` | ディレクトリの合計サイズ |
| `du -sh *`     | 直下の各項目サイズ       |
| `free -h`      | メモリ使用量             |

---

## 📅 システム情報

| コマンド           | 用途                        |
| ------------------ | --------------------------- |
| `uname -a`         | OS 詳細                     |
| `lsb_release -a`   | ディストリビューション情報  |
| `date`             | 日時                        |
| `date "+%Y-%m-%d"` | フォーマット指定            |
| `uptime`           | 稼働時間 / ロードアベレージ |
| `who`              | ログイン中ユーザー          |
| `history`          | コマンド履歴                |

---

## ⌨️ ショートカット（必修）

| キー      | 用途                               |
| --------- | ---------------------------------- |
| `Tab`     | 補完                               |
| `↑` / `↓` | コマンド履歴                       |
| `Ctrl+R`  | コマンド履歴の検索                 |
| `Ctrl+A`  | 行頭                               |
| `Ctrl+E`  | 行末                               |
| `Ctrl+U`  | 行頭まで削除                       |
| `Ctrl+K`  | 行末まで削除                       |
| `Ctrl+W`  | 直前の単語を削除                   |
| `Ctrl+L`  | 画面クリア (= clear)               |
| `Ctrl+C`  | 実行中のコマンド中断               |
| `Ctrl+D`  | EOF / ログアウト                   |
| `Ctrl+Z`  | フォアグラウンドプロセスを一時停止 |

---

## 🆘 困ったときの定番3コマンド

```bash
man <command>          # マニュアル
<command> --help       # 簡易ヘルプ
which <command>        # 実体パス
```

---

> 📌 このファイルは **使うほど育つ**。新しいコマンドを覚えるたびに追加していく。
