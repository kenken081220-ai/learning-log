# Day 02：Linux 基本コマンド 30 本

> 🎯 **今日のゴール**：ファイル・ディレクトリ操作、閲覧、検索の 30 コマンドを全部「手を動かして」確認する。

| 項目       | 目安                                             |
| ---------- | ------------------------------------------------ |
| 所要時間   | 3〜4 時間                                        |
| 前提       | Day 01 が完了している（WSL + Ubuntu）            |
| ゴール状態 | 30 コマンドの実行例がこの`day02.md` に記録される |
| 提出物     | この `day02.md` を埋めて push                    |

---

## 進め方

1. **練習用フォルダを作る**：失敗しても安全な場所で全部試す。
2. **コマンドを打つ → 結果を貼る**：それぞれのコマンドの実行結果をこの`day02.md` に貼り付ける。
3. **意味を1行で書く**：「これは何をするコマンドか」を自分の言葉で書く。

---

## 0. 練習用ディレクトリを作る

```bash
cd ~
mkdir -p ~/sandbox/day02
cd ~/sandbox/day02
pwd
```

期待される出力：

```
/home/kenta/sandbox/day02
```

ここから先は、すべてこの `~/sandbox/day02` の中で作業する。

---

## 1. ディレクトリ操作（5 コマンド）

### ① `pwd` — 現在地を表示

```bash
pwd
```

> 「**P**rint **W**orking **D**irectory」の略。迷子になったら最初に打つ。

### ② `ls` — ファイル一覧

```bash
ls          # 普通の一覧
ls -l       # 詳細（ロング）形式
ls -la      # 隠しファイルも含めた詳細
ls -lh      # サイズを人間に読みやすく（K, M, G）
```

> `-l`（詳細）`-a`（all）`-h`（human）はセットで覚える。

### ③ `cd` — ディレクトリ移動

```bash
cd /tmp     # 絶対パスで移動
cd ~        # ホームディレクトリへ（~ = /home/kenta）
cd ..       # 1つ上のディレクトリへ
cd -        # 直前のディレクトリへ戻る（超便利）
cd          # 引数なしでもホームへ
```

### ④ `mkdir` — ディレクトリ作成

```bash
mkdir myapp
mkdir -p src/components/ui    # -p は親もまとめて作る
```

### ⑤ `rmdir` — 空のディレクトリを削除

```bash
mkdir to_delete
rmdir to_delete
```

> 中身がある場合は `rm -r` を使う（後述）。

---

## 2. ファイル作成・閲覧・編集（7 コマンド）

### ⑥ `touch` — 空ファイル作成 / タイムスタンプ更新

```bash
touch hello.txt
touch a.txt b.txt c.txt   # 複数同時にも作れる
ls -l
```

### ⑦ `echo` — 文字列を出力

```bash
echo "Hello, Linux!"
echo "First line" > greeting.txt    # > で上書き保存
echo "Second line" >> greeting.txt  # >> で追記
cat greeting.txt
```

### ⑧ `cat` — ファイル全体を表示

```bash
cat greeting.txt
cat /etc/os-release      # OSの情報を見る
```

### ⑨ `less` — ページャで閲覧（長いファイル向き）

```bash
less /etc/services
# 操作: ↑↓で行移動、PageUp/PageDownでページ移動、/word で検索、qで終了
```

> 慣れないうちは「q を押せば終了できる」ことだけ覚えておけば OK。

### ⑩ `head` / `tail` — 先頭・末尾の N 行

```bash
head -n 5 /etc/services      # 先頭5行
tail -n 5 /etc/services      # 末尾5行
tail -f /var/log/syslog      # -f はリアルタイム監視（Ctrl+Cで停止）
```

### ⑪ `wc` — 行数・単語数・バイト数

```bash
wc -l greeting.txt    # 行数
wc -w greeting.txt    # 単語数
wc greeting.txt       # 全部
```

### ⑫ `nano` — 初心者向けエディタ（vim より易しい）

```bash
nano memo.txt
# 操作: 普通に文字を打てる、Ctrl+O で保存、Ctrl+X で終了
```

> vim も将来は必要だが、**今日は nano で OK**。

---

## 3. コピー・移動・削除（3 コマンド）

### ⑬ `cp` — コピー

```bash
cp greeting.txt greeting-bk.txt           # ファイルを複製
cp greeting.txt myapp/                    # ディレクトリにコピー
cp -r myapp myapp-copy                    # -r でディレクトリごと
```

### ⑭ `mv` — 移動 / リネーム

```bash
mv greeting-bk.txt backup.txt             # リネーム
mv backup.txt myapp/                      # 移動
```

### ⑮ `rm` — 削除

```bash
rm greeting.txt
rm -r myapp-copy                          # ディレクトリは -r
rm -i a.txt                               # -i で削除前に確認（推奨）
```

> ⚠️ **超重要**：`rm -rf /` は **絶対に打たない**。OS が消える伝説のコマンド。

---

## 4. 検索（4 コマンド）

### ⑯ `find` — 名前・条件でファイルを探す

```bash
find . -name "*.txt"           # カレント以下の .txt
find / -name "passwd" 2>/dev/null  # ルートから探す（権限エラーは捨てる）
find . -mtime -1               # 過去24時間以内に変更されたもの
find . -size +1M               # 1MB より大きいもの
```

### ⑰ `grep` — ファイル内の文字列検索

```bash
grep "root" /etc/passwd        # 単純検索
grep -i "ROOT" /etc/passwd     # 大文字小文字を無視
grep -n "ubuntu" /etc/os-release   # 行番号付き
grep -r "TODO" .               # ディレクトリを再帰的に
grep -v "comment" file.txt     # マッチしない行を表示
```

### ⑱ `which` — コマンドの実体パスを表示

```bash
which python3
which git
which ls
```

### ⑲ `man` — マニュアル

```bash
man ls
# 操作: ↑↓ で移動、/word で検索、q で終了
```

> 困ったら最初に打つコマンド。すべてのコマンドの「正式な使い方」が書いてある。

---

## 5. パイプとリダイレクト（4 コマンド）

> ここが Linux の **本当の力**。前のコマンドの結果を次のコマンドに渡す。

### ⑳ `|` — パイプ（前の結果を次のコマンドへ）

```bash
ls -la | grep ".txt"           # ls の結果から .txt を抽出
cat /etc/passwd | wc -l        # /etc/passwd の行数
ps aux | grep nginx            # 動いてるプロセスから nginx を探す
```

### ㉑ `>` / `>>` / `<` — リダイレクト

```bash
ls -la > listing.txt           # > は上書き
date >> listing.txt            # >> は追記
wc -l < listing.txt            # < は標準入力
```

### ㉒ `sort` / `uniq` — 並び替え / 重複除去

```bash
echo -e "banana\napple\nbanana\ncherry" > fruits.txt
sort fruits.txt                # アルファベット順
sort fruits.txt | uniq         # 重複除去
sort fruits.txt | uniq -c      # 出現回数を付ける
```

### ㉓ `tee` — 画面に出しつつファイルにも保存

```bash
ls -la | tee listing.txt
```

---

## 6. 権限（4 コマンド）

### ㉔ `ls -l` の読み方（再確認）

```bash
ls -l greeting.txt
```

期待される出力（例）：

```
-rw-r--r-- 1 kenta kenta 26 May  6 10:00 greeting.txt
```

```
-     rw-     r--      r--
種別  所有者  グループ  その他
```

| 文字 | 意味           |
| ---- | -------------- |
| `r`  | 読み (read)    |
| `w`  | 書き (write)   |
| `x`  | 実行 (execute) |
| `-`  | 権限なし       |

### ㉕ `chmod` — 権限変更

```bash
echo '#!/bin/bash' > run.sh
echo 'echo "Hello!"' >> run.sh

ls -l run.sh                   # 実行権限がない
./run.sh                       # → Permission denied

chmod +x run.sh                # 実行権限を追加
ls -l run.sh                   # rwxr-xr-x になる
./run.sh                       # → Hello!
```

数値表記（よく使うやつだけ）：

| 数値 | 表記      | 用途                         |
| ---- | --------- | ---------------------------- |
| 644  | rw-r--r-- | 一般的なファイル             |
| 755  | rwxr-xr-x | スクリプト・ディレクトリ     |
| 600  | rw------- | 自分しか読めない秘密ファイル |

```bash
chmod 755 run.sh
chmod 600 ~/.ssh/id_ed25519    # SSH 秘密鍵はこの権限じゃないと弾かれる
```

### ㉖ `chown` — 所有者変更（管理者権限が必要）

```bash
sudo chown root:root run.sh    # root 所有にする
sudo chown kenta:kenta run.sh  # 自分に戻す
```

### ㉗ `sudo` — 一時的に管理者権限で実行

```bash
sudo ls /root         # 普段は見えない /root の中
sudo apt update
```

---

## 7. システム情報（3 コマンド）

### ㉘ `df` — ディスク使用量

```bash
df -h                # -h で人間に読みやすい単位（GB / MB）
```

### ㉙ `du` — ディレクトリのサイズ

```bash
du -sh ~/sandbox     # -s 合計だけ -h 読みやすく
du -sh *             # カレント直下の各項目
```

### ㉚ `uname` / `whoami` / `date` — OS 情報・自分・日時

```bash
uname -a             # OSの全情報
whoami               # ログイン中のユーザー
date                 # 現在の日時
date "+%Y-%m-%d"     # フォーマット指定
```

---

## ✅ 確認課題（Day 02）

以下の **ワンライナー** をコマンドで作って、結果を貼り付けてください。

1. `/etc/services` ファイルの行数を数えて、結果を `~/sandbox/day02/services-count.txt` に保存する。
2. `~/sandbox/day02` 以下にある **すべての `.txt` ファイル** の名前を一覧表示する。
3. `/etc/passwd` の中で「`/bin/bash`」をシェルとして使っているユーザー数を数える。
4. 自分のホームディレクトリの **合計サイズ** を、人間に読みやすい単位で表示する。

ヒント：

```bash
# 1
wc -l /etc/services > ~/sandbox/day02/services-count.txt

# 2
find ~/sandbox/day02 -name "*.txt"

# 3
grep "/bin/bash" /etc/passwd | wc -l

# 4
du -sh ~
```

回答（自分で打って、出力をここに貼る）：

```bash
# Q1
$ wc -l /etc/services
[ここに出力を貼る]

# Q2
$ find ~/sandbox/day02 -name "*.txt"
[ここに出力を貼る]

# Q3
$ grep "/bin/bash" /etc/passwd | wc -l
[ここに出力を貼る]

# Q4
$ du -sh ~
[ここに出力を貼る]
```

---

## 🚀 発展課題（やる気があれば）

- [ ] `history` で過去のコマンド履歴を見る → `Ctrl+R` でインクリメンタル検索を試す
- [ ] tab 補完を意識して使う（コマンドやファイル名を途中まで打って Tab）
- [ ] `alias ll='ls -la'` を `~/.bashrc` に書いて、永続化する

---

## 📝 振り返り

```markdown
## 今日の気づき

- パイプ「|」の威力がすごい
- chmod の数値表記、最初は意味不明だったけど 4=r 2=w 1=x の足し算と分かった
- man ページが読めるようになった

## つまづいたところ

- xxxxx
- yyyyy

## 明日やること

- Day 03：プロセス管理、ユーザー、パッケージ管理
```

---

> ✏️ 編集が終わったら：
>
> ```bash
> cd ~/learning-log
> git add day02.md
> git commit -m "Day 02: 30 commands done"
> git push
> ```
