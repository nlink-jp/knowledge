# リリースエンジニアリング

## 署名・公証

### tar.gz 配布でも darwin バイナリは notarize できる（temp-zip パターン）

**事象:** Apple の notary service（`xcrun notarytool submit`）は zip / dmg / pkg
コンテナしか受け付けず、tar.gz は直接送れない。

**なぜ有効か:** notary ticket はバイナリの **CDHash（中身のハッシュ）をキーに Apple の
サーバに保存される**。最終配布フォーマットが何であっても、実行時に macOS が CDHash で
問い合わせて ticket を見つければ notarized として扱われる。

**適用方法:** packaging の前に「temp で zip 化 → submit → zip 破棄」を挟む。

```make
dist-darwin: cross-build-darwin
	@for arch in arm64 amd64; do \
		cp dist/$(BINARY)-darwin-$$arch /tmp/$(BINARY) && \
		(cd /tmp && zip -j /tmp/$(BINARY)-notary.zip $(BINARY)) && \
		scripts/notarize-darwin.sh /tmp/$(BINARY)-notary.zip "$(NOTARY_PROFILE)"; \
		rc=$$?; \
		rm -f /tmp/$(BINARY) /tmp/$(BINARY)-notary.zip; \
		test $$rc -eq 0; \
	done
	# この後は無修正の tar.gz / .deb / .rpm packaging でよい — バイナリは既に notarized
```

- `rm -f` で notarize 失敗時も temp を掃除し、`test $$rc -eq 0` で失敗を伝播する。
- ticket は CDHash 紐付けなので、submit 後にファイル名を変えても zip を作り直しても有効。

### notarytool 403 "required agreement missing/expired" は契約失効であってキー失効ではない

**事象:** それまで通っていた notarization が突然一律失敗し、ラッパースクリプトは
「Keychain profile not found」と報告した。

**なぜ:** スクリプトが事前 probe（`notarytool history`）の**終了コードだけ**を見て失敗理由を
決め打ちしていた。直接 `xcrun notarytool history --keychain-profile <profile>` を叩くと実際は
`403 A required agreement is missing or has expired` — Apple Developer Program のライセンス契約が
更新され、Account Holder が未同意だっただけで、キーもプロファイルも有効だった。

**適用方法:**
- ラッパーの失敗表示を鵜呑みにせず、必ず `notarytool history` を直接実行して実エラーを見る。
- `403 ... agreement ...` なら developer.apple.com/account で更新契約に同意する
  （App Store Connect の Agreements も確認）。数分で反映され、キー再登録は不要。
- ラッパースクリプトは probe の stderr を捕捉して**実エラーを必ず表示**し、
  403/agreement を検出したら契約再同意を案内するよう修正した（親切な誤診断は誤診断より悪い）。
- `notarytool history` の事前 probe は flaky（成功直後に別 arch で偽 fail することがある）。
  スクリプト経由で落ちたら `notarytool submit --wait` を直接叩いて迂回する。
- notarytool の keychain profile は**マシンローカル**（保存先は data-protection
  キーチェーン — 下の画面ロックの項を参照）。別マシンには同期されないので、
  ビルドマシンごとに `store-credentials` が必要。

### notarytool の資格情報は画面ロック中は読めない（消えたように見える）

**事象:** 同一マシン・同一プロファイルで 8 本連続で通っていた notarize が、無人実行の
途中から一律 `Error: No Keychain password item found for profile: <name>` で失敗し始めた
（2026-08、GUI 10 本一括リリース中）。プロファイル消失・キーチェーン破損に見えるが、
実際は**画面ロックがかかっただけ**だった。解除した瞬間に何の再登録もなく復旧した。

**なぜ:** `notarytool store-credentials` は資格情報を **data-protection キーチェーン**に
保存する（legacy な `security find-generic-password` では**ロック解除中でも見えない** —
これで消失と誤診しやすい）。data-protection キーチェーンの項目はコンソールロック中は
読み出し不可になるため、画面がロックされると notarytool は「item が無い」と報告する。
`security show-keychain-info login.keychain-db` が正常応答するのも誤診を誘う
（login.keychain-db 側は無関係）。

**適用方法:**
- このエラーを見たらまず `ioreg -n Root -d1 | grep IOConsoleLocked` — `Yes` なら
  資格情報は無事で、**画面を解除するだけ**でよい。プロファイル再作成は不要。
- 無人リリース（並列エージェント・長時間バッチ）は notarize が終わるまで画面ロックを
  保留するか、途中でロックされたら止まった分だけ後で再開する設計にする
  （tag 済み・release 未作成の状態からの再開は版数再利用にならない）。
- 消失と断定して `store-credentials` をやり直す前に必ずロック状態を確認する —
  再登録は不要な API キー操作であり、原因も誤って学習される。

### クラウド同期フォルダ配下のバイナリは SIGKILL され得る（provenance xattr）

**事象:** Dropbox 同期フォルダ配下の `~/bin` に Go バイナリを `cp` すると、起動即
`zsh: killed`（SIGKILL）。同じバイナリが `dist/` 直下（同期外）では動く。

**なぜ:** Dropbox の FileProvider extension は、sync フォルダにファイルが landing した時点で
`com.apple.provenance` 等の xattr を付与する（**同一マシン内のローカル `cp` でも付く**）。
`com.apple.provenance` は system-protected で `xattr -d` でも削除不可。弱い署名
（ad-hoc / linker-signed）と provenance の組合せを Gatekeeper が SIGKILL する。
この挙動は macOS のマイナーアップデートで強化され、「以前は動いていた構成」が突然壊れた。

**適用方法:**
- 同期フォルダ配下に置いた後に `codesign --force --sign - <binary>` で再署名すると通る
  （provenance は残るが、署名が「このマシンが今 sign した」ものになる）。
  同期先の**各マシンで**再署名が必要（署名は sync では再付与されない）。
- `cp` は宛先に新規 inode を作るので xattr が新規付与されるが、Finder の同一ボリューム内
  「移動」は rename（inode 保持）なので発火しない。`ditto` も可。素の `cp` を避ける。
- `spctl --add` は最新 macOS で deprecated（"This operation is no longer supported"）。
- **これは環境/配置の問題でコードバグではない**。子プロセスの即死
  （`read response: EOF` / `broken pipe`）を見たら、まず `<binary> --version` の
  exit code（137 = SIGKILL）と配置場所（同期フォルダ配下か）を確認する。
- プロジェクトの Makefile に個人環境向けの `install:` target（`~/bin` 決め打ち cp +
  codesign）を入れない。プロジェクトは `make build` → `dist/` まで。個人環境への配置は
  dotfiles 側のスクリプトで吸収する。

### GUI .app の署名は CLI と別パイプライン

**事象:** CLI 用の署名/notarize スクリプトは単体 Mach-O 前提で、.app バンドルには流用できない。

**要点**（正規手順は CONVENTIONS.md §Code Signing → GUI app signing）:
- **WebView 系（Wails / Tauri）は entitlements 最小 2 つが必須**:
  `com.apple.security.cs.allow-jit` + `com.apple.security.cs.allow-unsigned-executable-memory`。
  無いと WKWebView の JS が Hardened Runtime に殺され、フロントエンドが**無言で真っ白**になる。
- **ネイティブ Swift / AppKit は JIT entitlements 不要**。Hardened Runtime のみで動く。
  localhost への HTTP も Info.plist の `NSAppTransportSecurity` 側で対応でき、entitlement 不要。
- **`cp -r` は禁止、`ditto` を使う**: バンドル署名は xattr に格納されるため、`cp -r` は署名を
  壊し「Code Signature Invalid」で起動即死する。配布 zip 化も `ditto -c -k --keepParent`。
- **署名順序:** build → deep 署名（`--force --deep --options runtime --timestamp
  --entitlements`）→ ditto → notarize（.app は temp zip 化して submit）→
  `stapler staple`。バンドル形式は staple できるのでオフライン first-launch でもダイアログが
  出ない。CLI 単体 Mach-O は staple 不可（オンライン check が走る）。
- **Tauri は `tauri build` が env var（`APPLE_SIGNING_IDENTITY`）を見て bundler 内で署名**する。
  Tauri 内蔵 notarize は独自の env（Apple ID + パスワード）を要求し notarytool の keychain
  profile を使えないため、無効のままにして自前で xcrun notarytool を回すのが楽。
  DMG ファイル名は Rust triplet arch（`aarch64`）で `uname -m`（`arm64`）と一致しない。
  `package` target を `build` 依存にすると再ビルドで staple が剥がれる。
- Swift Package Manager ベースの GUI は `.app` バンドル構造（`Contents/MacOS/` 等）を
  Makefile で手動組み立てし、最後に codesign する。

### `ditto -c -k` は拡張属性を `._` 項目として zip に入れる — `unzip` で展開すると `.app` の封が壊れる

**事象:** GUI の配布 zip を `/usr/bin/ditto -c -k --keepParent X.app X.zip` で作っていた。公開中の 19 本のうち 18 本に
`._CodeResources`・`._Info.plist`・`._AppIcon.icns` などの `._*` 項目が 9〜21 個入っていた（中身は
`com.apple.provenance` などの拡張属性）。この zip をコマンドラインの `/usr/bin/unzip` で展開すると `.app` の中に
`._` ファイルができ、`codesign --verify --deep --strict` も `spctl --assess` も「a sealed resource is missing or invalid」で
失敗した。Finder・`ditto -x -k`・Homebrew の展開では `._` が拡張属性に戻されるので問題は出ない。署名・公証・staple・
Gatekeeper の検査（`ditto -x -k` で展開して行っていた）はすべて合格しており、誰も気付かなかった
（2026-09-27、macOS 27.0、実測）。

**なぜ:** ditto は既定で、拡張属性とリソースフォークを AppleDouble（`._` 項目）として zip に書く（`man ditto` の
`--norsrc`・`--noextattr`）。`.app` の封は拡張属性ではなくファイル（`_CodeSignature/`、staple された ticket、各 Mach-O の中の
署名）にあるので、`._` は不要なうえ、`unzip` ではファイルとして封の中に入り込む。

**適用方法:**
- 配布 zip は `/usr/bin/ditto --norsrc --noextattr -c -k --keepParent X.app X.zip` で作る。19 本すべてのアプリを
  この形で zip し直し、普通の `unzip` で展開して `codesign --verify --deep --strict`・`stapler validate`・
  `source=Notarized Developer ID` が保たれることを確かめた（実測。1 本は公証から通しで実施）。
- 「バンドルの署名は拡張属性にある」という説明は `.app` には当てはまらない。この組織の規約もそう書いていて、
  それが `ditto -c -k` を勧める理由になっていた。
- リリース検査は、公開する zip に `._*` と `__MACOSX/` が無いことを確かめる（組織では `verify-app-zip.sh`、
  作る側の行は check-org 検査 19）。展開の検査を `ditto -x -k` だけで行うと、この欠陥は見えない。
- 同じ種類の問題は Linux の tar にもある（`COPYFILE_DISABLE=1` と `--no-xattrs`。build-and-packaging の項）。
  Info-ZIP の `zip` で作った CLI の zip は、抜き取った 8 本とも `._` が 0 件だった。

### SwiftPM のリリースビルドには作り手の絶対パスが残る — `strings` では見えない

**事象:** `swift build -c release` で作った実行ファイルに、中間生成物（`.o` など）の絶対パスが残っていた。
ホームディレクトリの名前、つまり作り手のアカウント名が配布物に入る。1 つのアプリで `/Users/` が 47 か所、
`nm -ap` の `OSO` の行が 23 行あった（Swift 6.4.4、macOS 27.3.1、実測）。

**なぜ:** リンカがデバッガのために、元の `.o` の場所をシンボル表に書く（`OSO` の行、実測）。署名と公証は
この中身を問わない。同じファイルに `strings -a` を掛けると 0 件で、無いように見えた（実測）。

**適用方法:**
- リリースの実行ファイルは、`.app` に写した後、**署名の前に** `strip -S` を掛ける。掛けた後は、上の 2 つの数が
  どちらも 0 になり、公証も通った（実測）。署名の後に掛けると、中身が変わって署名が合わなくなる（推定）。
- 確かめるのは配布物の現物で、`LC_ALL=C grep -a -c '/Users/' <実行ファイル>` か `nm -ap <実行ファイル> | grep OSO` を使う。
  `strings` の 0 件を根拠にしない。
- `strip -S` を掛ける前のビルドは手元に残す。落ちたときの記録を読むのに要る（推定）。

### dist/ のバイナリ再署名は、そこから起動中の常駐プロセスを殺す

**事象:** `make build` が `dist/<binary>` を上書き + `codesign --force` で再署名した結果、
そのバイナリから起動していた常駐 daemon が macOS に kill され、データ記録が 30 分以上
無言で欠落した。

**なぜ:** 実行中バイナリのコード署名が変わると macOS がプロセスを落とす。LaunchAgent 未登録
だと `KeepAlive` による自動復帰も効かない。

**適用方法:**
- 常駐 daemon は `dist/` からではなく **`.app` 同梱パス**（`Contents/Resources/<binary>`）から
  起動させる。`make build` の影響を受けず、LaunchAgent の `KeepAlive` で復帰する。
- ビルドを伴う作業の前後で daemon の status（最終サンプル時刻等）を確認する。
  長い欠落は自分のビルドが落とした可能性を疑う。

### Hardened Runtime で署名した CLI は、子プロセスへ `DYLD_*` を渡さない

**事象:** Developer ID + Hardened Runtime で署名した timeout を通してコマンドを起動すると、`DYLD_LIBRARY_PATH` だけが
子の環境から消えていた（他の変数は届く。macOS 27 で実測）。macOS 標準の `/usr/bin/env`・`nice`・`nohup` も、
同じく `DYLD_*` を渡さなかった（実測）。

**なぜ:** macOS は制限付き（Hardened Runtime・SIP 保護）のプロセスの環境から `DYLD_*` を取り除き、その環境が子へ
受け継がれる（振る舞いは実測。仕組みの一次資料は未確認）。entitlement
`com.apple.security.cs.allow-dyld-environment-variables` を付ければ通るが、そのプロセス自身への
`DYLD_INSERT_LIBRARIES` も許すことになる。

**適用方法:**
- 子を起動する署名済みの CLI（ラッパー・スーパーバイザ）では、`DYLD_*` が子へ届かないことを README の限界に書く。
- entitlement を付けるかは、注入面の拡大と引き換えに判断する（timeout は付けず、macOS 標準のラッパーと同じにした）。
- 環境の受け渡しに関わる振る舞いは、配布ビルド（署名済み）で確かめる。

## 配布物の検証

### fail-open な工程 + 表示するだけの検証器 = 緑のまま欠陥出荷

**事象:** notarize スクリプトは「資格情報の無い協力者でもビルドできるように」
プロファイル疎通失敗時に警告を出して**未 notarize のまま正常終了**する設計
だった。Apple の開発者規約が更新されて疎通確認が失敗した日、リリースは
そのまま進み、**未 notarize の zip が全チェック緑で公開された**。検証器
（verify-release）は Gatekeeper 判定（spctl）を*表示していた*が、
`spctl … | head -2` の形だったため**パイプ終端の exit code しか見えず**、
`rejected` が出ても連鎖は止まらない。さらにリリース実行側が工程出力を
`tail -1` で圧縮していたため、表示されていた `rejected` の行も人間に
届かなかった。3 つの失敗が積み重なって初めて成立した事故である。

**適用方法:**
1. **fail-open を許した工程には、下流に決定論的なゲートを置く。** 成功時に
   のみマーカーファイル（例: `<zip>.notarized`、`status: Accepted` を確認
   してから touch）を書き、検証器はその存在を要求する。オンライン照会
   （spctl はチケット伝播が遅れる）ではなくローカルの決定論で判定する。
2. **`cmd | head` / `cmd | tail` はパイプ終端の exit を返す** — 判定に使う
   コマンドをパイプに入れるな。表示用と判定用を分ける。
3. **リリース工程の出力を圧縮するなら、成功トークンを grep せよ。**
   `tail -1` は「最後の行がたまたま成功メッセージ」に依存しており、失敗時は
   ヒント行が最後に来て成功に見える。`grep Accepted` は失敗時に空になる。
4. ゲートは**両方向を実地で試す**: マーカーありで通ること、無しで落ちること。
   片方向だけの確認は「発火しないゲート」を検出できない。
5. zip の notarize はバイトを変えない（staple 不可の CLI 配布物）。事後に
   同一 zip を再提出すれば公開済みアセットも sha もそのまま正常化できる —
   再アップロード不要かの判断材料として覚えておく。
6. **2026-08 に全数展開済み（GUI 15 + CLI 60）**: canonical の notarize スクリプト
   両変種がマーカーを書き（開始時に旧マーカーを rm — 再ビルドされた成果物の隣に
   古い判定を残さない）、各リポの `make verify-release` が二重ゲートで判定する。
   第二ゲートは配布形式で異なる: **GUI はオフラインの `stapler validate`**
   （staple 済み bundle はオンライン照会不要）、**CLI は `-nt` の鮮度テスト**
   （zip は staple 不可なので「マーカーが zip より新しい」ことを要求 — マーカー後に
   再ビルドされた zip は再 notarize しない限り落ちる）。vendored コピーは
   check-org check10 が byte 比較で drift を検出する（slack-router の
   build-tools/ 配置も対象）。
7. **マーカーゲートは、その後ろのレシピを守らない。** テンプレより先に
   `verify-release` を書いたリポでは、最後のブロックが
   `unzip && binary --version && spctl | head -2` を連鎖させ、その 1 文の末尾に
   `|| true` を置いていた。エスケープは unzip と `--version` にも掛かるので、
   **展開できない zip が合格する**。各工程を単独で判定し
   （`if ! …; then rc=1; elif …`）、ブロックは `exit $rc` で終え、`|| true` は
   情報表示の spctl 行だけに許す。加えて、同梱バイナリの `--version` が
   **タグを含むこと**を要求する —— 別タグのビルドが残った zip は notarize 系の
   2 ゲートを通過し、ここでしか捕まらない。証明は対照で: 新しいマーカーを添えた
   「空ファイルをリリース zip 名にしたもの」が非ゼロで落ちること。check-org の
   check10 が比べるのは *vendored スクリプト*であって Makefile のレシピではないため、
   この種類はリポごとに直す —— 遅くともそのリポの次のリリースの最初の工程として。
8. **その対照にも対照が要る。** 7 の「空ファイル 1 状態」は*何かを*拒むことしか
   示さない。旧形が具体的に何を見逃すかは、**6 状態（マーカー無し / 正常 /
   別タグのビルド / 展開不能 / 起動不能 / マーカーが古い）を旧形と新形の両方に
   当てて**初めて出る。voice-scribe の実測では旧形が **6 状態中 3 つを exit 0 で
   通した**（別タグ・展開不能・起動不能）。同梱バイナリはスタンドインのシェル
   スクリプトでよく、ビルドは要らない。
   **落とし穴:** 最初の実行は全 6 状態が両形とも exit 2 になり、「比較が動いて
   いる」ように見えて何も比べていなかった。zip とマーカーを続けて作ると mtime が
   同秒になり `-nt` が偽になるので、**全状態が試験対象のブロックに届く前に第 2
   ゲートで死ぬ**。兆候は「**通るはずの状態（正常）が落ちている**」こと —— 対照表
   は必ず成功側の行を含め、それが緑であることを先に確認する。修正は sleep では
   なく mtime の明示指定（zip を `touch -t` で過去にしてからマーカーを touch）。


macOS の署名・notarization、リリースアーカイブ、Homebrew tap 配布に関する知見集。
各項目は「事象 → なぜ → 適用方法」の構造で、実プロジェクトで踏んだ事例から抽出している。
規範的なルールは [CONVENTIONS.md](https://github.com/nlink-jp/.github/blob/main/CONVENTIONS.md)
（§Release Archive Standard, §Code Signing and Notarization）を参照。本書はその背後にある
「なぜ」と、ルール化しきれない落とし穴を扱う。

---

### リリースアーカイブは「公開物を実ダウンロード」して検証する

**事象:** ビルドログとローカル dist が正しくても、公開資産の中身が意図通りとは限らない。
全 org 監査（52 リポ / 171 アーカイブ）で、ある zip の README/LICENSE 欠落を検出した。

**適用方法:**
- `gh release download` で**公開資産を実 DL → 展開して検査**する。検査項目:
  canonical バイナリ名 / `file` での arch 一致 / README.md + LICENSE 同梱 / darwin の署名。
- **`.app` の zip は `ditto -x -k` で展開する。`unzip` は禁止** — unzip は symlink/xattr を
  壊し、`codesign --verify --deep` が「a sealed resource is missing or invalid」と
  **誤失敗**する（元 zip は健全なのに）。
- **`spctl -a -t exec` は bare CLI Mach-O を仕様上 reject する**（"the code is valid but does
  not seem to be an app"）— notarize の有無と無関係。CLI の確認は
  `codesign --verify --strict` + `Authority=Developer ID Application` + Identifier 一致で行う。
  `spctl` で "accepted, source=Notarized Developer ID" と評価できるのは `.app` だけ。
- **bare CLI の notarize 有無そのものは `codesign --test-requirement="=notarized" --verify`
  で直接確認できる** — 通れば `explicit requirement satisfied` を返す。上記の
  「`spctl` が使えないので Authority と Identifier で代替する」より一段強い確認で、
  「署名は正しいが notarize されていない」バイナリを弾ける。ローカル dist ではなく
  `gh release download` した公開資産に対して実行すること（2026-08-23, mcp-bridge v0.1.0 で実証）。
  - **ただしこの検査は notarize 直後には落ちる。** bare Mach-O は staple できずチケットが
    オンライン参照になるため、`notarytool` が `Accepted` を返した直後でも数十秒〜数分は
    `code failed to satisfy specified code requirement(s)` を返す。**これを notarize 失敗と
    読み違えないこと** — 権威は `notarytool` の `Accepted` であり、この検査が見ているのは
    チケットの配信状況にすぎない。アップロード後に公開資産へ対して実行すれば自然に待ちが入る。
    それでも落ちるなら until ループで再試行する（2026-08-23, mcp-bridge v0.1.1 で遭遇）。
- **`git tag`（lightweight）は `git describe`（annotated 限定）から見えない**。Makefile の
  版数導出は `git describe --tags`（lightweight 込み）を使う。

### リリース zip 内の実行ファイルは canonical 名にする

**事象:** `zip -j` は渡したファイルの basename をそのままエントリ名にするため、per-arch
成果物（`tool-darwin-arm64`）を直接固めると zip 内のバイナリに arch サフィックスが残り、
利用者が配備時に rename を強いられる。32 ツールで一括修正になった。

**適用方法:** stage-and-zip パターン — per-arch 成果物を canonical 名でステージコピー
してから固める。

```make
$(eval STAGE=dist/_pkg-$(GOOS)-$(GOARCH)) \
rm -rf $(STAGE) && mkdir -p $(STAGE) ; \
cp dist/$(BINARY)-$(GOOS)-$(GOARCH)$(EXT) $(STAGE)/$(BINARY)$(EXT) ; \
zip -j $(ARCHIVE) $(STAGE)/$(BINARY)$(EXT) LICENSE README.md ; \
rm -rf $(STAGE) ; \
```

- 単一 Mach-O の `cp` は署名を保持する（.app バンドルと違い ditto 不要）。
- notarization は CDHash 紐付けでファイル名に依存しないため、rename しても通る。

### CLI は `--version` フラグに応答必須（brew test が叩く）

**事象:** `version` サブコマンドしか持たないツールは、共有 formula テンプレートの
`assert_match version.to_s, shell_output("#{bin}/<name> --version")` により `brew test` が
"unknown flag" で失敗する。`brew install` は成功するので tap 掲載後に初めて露見し、
4 本まとめてパッチ版を切ることになった。

**適用方法:**
- scaffold 時点で `--version` を通す（cobra なら `rootCmd.Version = Version`）。
  サブコマンドは互換のため残し、`SetVersionTemplate` で出力を一致させる。
- 回帰テストでは **`rootCmd.Version` をテスト内で代入しない** — 代入するとフラグが生えて
  壊れたバイナリでも通ってしまう。本番 init での結線（`rootCmd.Version != ""`）を検査する。

### アップロード前にビルド済みバイナリの `--version` を確認する

**事象:** `VERSION ?= dev` のハードコードのまま `make build-all` を実行し、全リリース
バイナリのバージョンが `dev` になった状態でアップロードしてしまった。

**適用方法:**
- Makefile は `VERSION ?= $(shell git describe --tags --always --dirty 2>/dev/null || echo dev)`
  を最初から使う（`?=` なので手動指定も可能なまま）。
- `make build-all` 直後に `dist/<binary>-darwin-arm64 --version` を実行し、期待する
  バージョン文字列と一致してからアップロードする。リリースチェックリストに含める。

### GUI の初版がアプリアイコン無しで出た — リリース検査は、公開する zip の中のアイコンを見る

**事象:** 新しいメニューバーアプリ（Swift、`.app` を Makefile で組み立てる）の初版を、アプリアイコン無しで公開した。
`make verify-release` は公証の印・staple・Gatekeeper・リンクした SDK・版数をすべて確かめて合格し、独立検証も
指摘しなかった。利用者がインストールした後に気付いた（2026-09-27）。

**なぜ:** 足場を作ったとき、アイコンの生成と `CFBundleIconFile` を入れていなかった。組織の文書の GUI の例には
アイコンのコピーがあるが、それを確かめる検査がどこにも無い。署名と公証はアイコンが無くても通る。
メニューバー常駐アプリは Dock に出ないので、開発中にアイコンを見る場面がほとんど無い。

**適用方法:**
- 足場の段階でアイコンを入れる。元画像は描画スクリプトで作り（net-meter と同じ `scripts/gen-icon.swift` →
  `assets/AppIcon-1024.png` → `make-icns.sh`）、組み立ては元画像が無ければ失敗させる（警告で続けない）。
- `verify-release` で、**利用者がダウンロードする zip の中**にアイコンがあることを確かめる。この組織では共通の
  スクリプト（`.github` の `templates/verify-app-zip.sh`。zip の AppleDouble も拒否する — 次の項目）を各 GUI リポジトリにそのまま置いて呼ぶ。判定は、
  最上位の `.app` がちょうど 1 つ・`Info.plist` の `CFBundleIconFile`・`Contents/Resources/<そのファイル>` が項目名の
  **完全一致**で存在・中身が icns（先頭 4 バイト）。部分一致だと、zip に混ざる AppleDouble の `._AppIcon.icns` を
  アイコンと取り違える（公開中の 18 本の zip に実際に入っていた）。
- 既存リポジトリを直すだけでは、新しく作るリポジトリに届かない（今回の欠落は新しいリポジトリで起きた）。
  組織の健全性検査（check-org 検査 18）が、`.app` を作る Makefile の `verify-release` に呼び出しが無ければ落とす。
- 検査は、通るべき状態と落ちるべき状態の両方で演習する（`scripts/exercise-app-zip-gate.sh`: 作り物の zip 12 状態と、
  公開中の zip 19 本）。

### 同梱物のあるパッケージは「サイズ」で真っ先に嘘がばれる

**事象:** GUI アプリに CLI バイナリを同梱するリリースで、`make clean` 直後に
`make package` を実行したところ、**同梱が黙ってスキップされたまま notarize まで通過**した。
zip が 1.2MB（正常なら約 10MB）だったことで、アップロード前の検証で気づいた。

**なぜ:** 同梱処理が `[ -x "$CLI_BIN" ]` のような存在チェックで、無ければ警告を出して
続行する作りだった。`make clean` は素の名前のバイナリを消し、`package` が依存する
`build-all` はプラットフォーム接尾辞付きの名前しか作らないため、参照先が存在しなかった。
署名も notarize も「中身が欠けていること」は検出しない。

**適用方法:**
- **アップロード前に必ずアーカイブを展開し、中身を数える**。同梱物の有無、実行ファイルの
  `--version`、署名（`spctl --assess`）を実物に対して確認する。
- 同梱物のサイズは最も安価な健全性指標。桁が変わったら疑う。
- 依存ステップが「無ければ警告して続行」なら、**リリース経路では失敗させる**方が安全。
  開発時の利便性のための緩さが、そのままリリース事故になる。

### 別アセットの配布物は、作ることと確かめることを make package と verify-release に入れる — 手順書に書いただけでは毎回飛ぶ

**事象:** MCP サーバーの同梱スキルを、バイナリとは別のリリースアセットで配る決定をした（2026-07）。
`make package-skill` はあったが、リリースの手順にも `make package` にも組み込まれていなかった。
実際に付いたのは 2 回だけで、その後の 17 回のリリースにはバイナリしか無かった。リリースから
スキルを入れた利用者は、サーバーが受け付けなくなった引数を教える古いスキルを使い続けた
（2026-11 の issue で発覚）。

**なぜ:** バイナリの zip は `verify-release` が必須にしていたが、スキルの zip を必須にする仕組みは
無かった。文章でしか求めていない手順は、急いでいるリリースで最初に飛ぶ。

**適用方法:**
- 別アセットは `make package` の前提に入れて、バイナリと一緒に作る。
- `verify-release` の前提に、それを確かめるターゲットを置き、次の場合に失敗させる。
  - その版のファイルが無い。
  - 中身が `git ls-files` の管理下のファイルと一致しない（余計なファイルがある、足りない）。
    zip の一覧を比べる。
  - 中身が作業ツリーと違う。展開して `cmp` で比べる。
  - 版が `-dirty`。未コミットの内容がタグの名前で出ていく。
- `make install-skill` のような開発者向けの導入も、作った zip を展開して入れる。ソースの木を
  写すと、パッケージの欠陥が開発者の手元で表に出ない。
- 手元の検査では、上げたかどうかは確かめられない。AGENTS.md に「バイナリと一緒に上げる」と書き、
  残る穴として認めておく。

### 借りた検証機で ssh 越しに cask を確かめるとき、プロセスがあっても起動していない — 初回の確認ダイアログで止まる

**事象:** macOS 26 の検証用 VM に ssh で入り、公開 tap から cask を `--appdir="$HOME/Applications"` で入れて `open` した
（2026-11）。`open` は 0 で終わり、アプリのプロセスもあった。しかし新しく出た窓は CoreServicesUIAgent の 260×290 だけで、
アプリの窓は無かった。インターネットから入れたアプリを初めて開くときの確認ダイアログである。VM の画面の前の人が
「開く」を押すと、アプリの窓が出た。quarantine 属性の値は `0181` から `01c1` に変わった。ほかに 2 つあった。
`brew install` が、入れたものと無関係な他ツールの古いキャッシュとログを消した。`brew uninstall --cask --zap` と
`brew untap` の後も、ダウンロードした zip のキャッシュが `~/Library/Caches/Homebrew/` の `Cask/` と `downloads/` に
残った（いずれも実測）。

**なぜ:** cask は quarantine 属性を保つ（上の tap の記事）。初回起動の確認は LaunchServices の UI で、ssh からは
操作できない。プロセスは確認を待つ間も存在する。キャッシュとログの削除は、Homebrew が install の後に走らせる定期の
cleanup である（`HOMEBREW_NO_INSTALL_CLEANUP` で止まる — Homebrew の man の記載）。ダウンロードのキャッシュは
uninstall の対象ではない。

**適用方法:**
- 「起動した」はプロセスではなく窓で判定する。`CGWindowListCopyWindowInfo([.optionOnScreenOnly], kCGNullWindowID)` を
  所有者名で絞って層と寸法を読む小さな Swift の道具を、手元で `-target arm64-apple-macos<版>` で作って送る。
  所有者名と寸法は画面収録の許可なしで取れた（実測。窓のタイトルは読んでいない）。
- 確認ダイアログは検証機の前にいる人に押してもらう。そのとき窓の見た目も見てもらうと、目視の確認が同じ 1 回で済む。
- 借りた機械では、`brew` の前に `HOMEBREW_NO_AUTO_UPDATE=1 HOMEBREW_NO_INSTALL_CLEANUP=1` を付ける。
- 置く物と撤去方法を始める前に決め、終わったら順に外して確かめる。終了はパスで絞った `pkill -TERM`
  （AppleScript の quit は Apple Events の許可を求めうるので使わなかった — 推測）→ アプリが消える前に
  `lsregister -u <アプリ>` → `brew uninstall --cask --zap` → `brew untap` → 送った道具 → ダウンロードのキャッシュ。
  最後に、アプリ・登録（`lsregister -dump` に識別子が無い）・tap・キャッシュ・アプリが書く場所が全部無いことを見る。

## 版数・公開・手順

### 一度公開したバージョン番号を再利用しない（fix-forward）

**事象:** GitHub Release が存在するタグを削除して貼り直すと、リリースが Draft に戻り
"Latest" 指定も失われ、手動復旧が必要になった。

**なぜ:** 利用者が既にダウンロードしたバイナリと同じバージョン番号の別バイナリが世に出ると、
バージョン番号が識別子として機能しなくなる。

**適用方法:**
- 既公開資産に影響する修正でも再リリースせず、次のパッチ/マイナーリリースで自然に直す
  （fix-forward）。
- タグを消す前に必ず `gh release list` でリリースの有無を確認する。リリースが無いタグに
  限り貼り直してよい。

### 脆弱性ゲートは版数を使う前に走らせる — タグとリリースを先に作ると、止まったときに空のリリースが残る

**事象:** 手順書の順は「タグ → 空のリリースを作る → ビルド」だった。ある CLI のリリースで、タグを push して
リリースを作った後、`make package` の前提にした `govulncheck` が前日に公開された勧告で止まった。版数は
再利用できないので次のパッチ版で出し直し、止まった版はアセットの無いリリースとして注記つきで残った（実測）。

**なぜ:** 勧告のデータベースは、ソースが変わらなくても動く。昨日通ったゲートが今日止まるのは正常である。
止まる位置が版数を使った後だと、欠番と空のリリースが残る。一方でビルドは版数を `git describe --tags` から
読むので、タグはビルドより前に要る。

**適用方法:**
- リリースコミットを作ったら、push する前に `make vuln` を単独で走らせる。指摘が出たら、push していない
  リリースコミットを `git reset --soft HEAD~1` で戻し、修正を独立したコミットにしてからリリースコミットを
  作り直す。版数はまだ使われていない。
- タグ → ビルド → 検証（`verify-release`）が通ってから `gh release create` する。タグの後でビルドや検証が
  止まっても、リリースがまだ無いので空のリリースは公開されない。
- `package` の前提にしたゲートは外さない。単独で走らせた後、ビルドまでの間にもデータベースは動く。

### prebuilt-binary Homebrew tap の作法と検証

**事象:** ソースビルドすると Developer ID 署名が剥がれる。tap は署名+notarize 済み
リリース zip をそのまま入れる prebuilt 方式にする。

**適用方法:**
- **formula（Go CLI）**: `depends_on arch: :arm64` + `depends_on :macos`、
  `bin.install "<name>"`。資産名にバージョンが中間に入る形式では brew の自動 version 検出が
  効かないため `url` ハードコード + `version` 明示。`brew style` の ComponentsOrder は
  `url` が `version` より前を要求するので、`url` に `#{version}` 補間は使えない。
- **新しい macOS を要求するアプリは cask の下限を明示的に設定する。** 共有テンプレートの
  既定 `:big_sur` のままだと、動作しない OS に対応していると広告することになり、しかも
  何も失敗しない——アプリが動かない環境に cask が入ってしまう。シンボルはマーケティング名
  ではないので Homebrew 自身の表から読む（`brew ruby -e 'puts MacOSVersion::RELEASES'`
  または `Library/Homebrew/macos_version.rb`。26 が `:tahoe`、27 が `:golden_gate`）。
- **`zap` がアプリの保存状態を消すべきかは、チェック項目ではなく判断である。** *システム側*の
  設定を変更し、変更前の値の記録を保持するツールでは、その記録を zap で消すと
  「変更されたまま戻す記録がない」状態を作る——`zap` はシステム設定自体を戻せない。
  この種の記録は残し、アンインストール前にアプリ内で取り消すよう利用者に伝える。
- **cask（GUI .app）**: `depends_on macos: :big_sur`（文字列形は style が symbol 形に矯正）、
  `zap trash: [...]`。
- **cask が notarization の真テスト**: formula は brew が quarantine xattr を剥がすが、
  cask は保持する → `spctl -a -t exec` がフル Gatekeeper 判定を行う。
  クリーンマシンで "accepted, source=Notarized Developer ID" になれば署名保持の決定的証明。
- **クリーン VM が無いときの代替検証**: 公開 Release から zip を DL → 自分で
  `com.apple.quarantine` xattr を付与 → `codesign --verify --strict` + quarantine 付きで実行。
  quarantined な notarized バイナリが実行できれば Gatekeeper のオンライン判定を通過した証拠。
- **公開前検証は local tap で GitHub 不要**: tap リポの working copy を
  `$(brew --repository)/Library/Taps/<org>/homebrew-tap` に clone すれば
  `brew install <org>/tap/<name>` が動く（url は公開 release 資産を指すので DL 可能）。
  `brew audit --tap` は Casks/ ディレクトリが無いと cask を検査しない。
- ssh 越しの brew は PATH に無い（`/opt/homebrew/bin` は `.zprofile` 経由）→
  `eval "$(/opt/homebrew/bin/brew shellenv)"` を先頭に。cask install は
  `--appdir="$HOME/Applications"` で sudo プロンプト（非対話 ssh でハング）を回避できるが、
  **`--appdir` は uninstall には渡せない**（receipt から解決される）。
- 後片付けは uninstall → untap の順（installed 成果物が残っていると untap が拒否される）。

### tap に push しても、利用者の `brew upgrade` は古い版のままのことがある — 案内は `brew update` から

**事象:** 自前の tap に cask の新しい版（0.1.0 → 0.1.1）を push した直後、利用者が `brew upgrade --cask <name>` を
実行すると「Not upgrading <name>, the latest version is already installed」と出た。Homebrew がこの Mac に持つ tap の
写し（`brew --repository <org>/tap`）は、ひとつ前のコミット（0.1.0 の cask）のままだった。`brew update` の後に同じ
`brew upgrade` を実行すると 0.1.1 に上がった（2026-09-27、macOS 27.0、1 回）。0.1.0 はその数十分前に同じ Mac で
入れていた。

**なぜ:** `brew upgrade` が最初に行う自動更新は、公式の API データは取り直したが、第三者 tap の写しは進めなかった
（観測）。直前の更新からの経過時間で tap の取り直しを省いたのかもしれないが、確かめていない。

**適用方法:**
- 新しい版を出したら、利用者への案内は `brew update` → `brew upgrade --cask <name>`（formula なら `--cask` なし）の
  2 段にする。
- 「最新が入っている」と出たら、まず tap の写しを見る:
  `git -C "$(brew --repository <org>/tap)" log --oneline -1` と、そのファイルの `version`。
- 公開側が正しいかは、tap のリポジトリの内容と、公開した zip の sha256（ダウンロードして計算）で確かめる。
  利用者の Mac の写しが古いことは公開の欠陥ではない。

### CLI が「黙った成功」を失敗に直すと、同梱する GUI では画面が消える — 同梱の前に失敗時の戻り値を新旧の公開版で比べる

**事象:** 使用量の CLI が、読めない取り込み元を「空」とみなして成功していたのを、残りを取り込んだうえで誤りを返す
ように直した。CLI としては正しい。ところが同梱する GUI 2 本は「取り込む → 数字を読む」を 1 つの処理にしていて、
取り込みの失敗で数字を読むのもやめる。CLI だけを差し替えて出せば、片方の場所を読めない利用者の画面から、
それまで出ていた数字が消えるところだった（2026-12、公開前に気付いた）。
`--json` の出力を新旧で比べる検査は全部一致しており、これを見つけなかった。

**なぜ:** 呼ぶ側にとっての約束は出力だけではない。終了コードも約束で、しかも失敗する条件を作らないと現れない。

**適用方法:**
- 同梱の版を上げる前に、**いま公開している GUI の中の CLI** と新しい CLI を、失敗する条件（読めない場所・無い場所・
  壊れた設定）で走らせ、終了コードを比べる。手元の作業版どうしでは、公開版との差が見えない。
- 変わった条件ごとに、GUI がどう見せるかを決めて直す。一部の失敗なら、残りの数字は出したまま理由を添える。

### 同梱するバイナリの版数文字列は明示的に固定する

**事象:** タグ後に Makefile の1行だけ直したところ、`git describe` が
`v0.1.0-1-g<sha>` を返し、**同梱バイナリの版数表示がリリース版でない文字列**になった。

**なぜ:** 版数を `git describe --tags` から取る構成では、タグ以降に何かコミットすると
（それがコンパイル対象でなくても）版数文字列が変わる。

**適用方法:** 同梱物をビルドするときは `make build VERSION=vX.Y.Z` のように**明示指定**する。
コンパイル対象に差分が無いことを `git diff --stat <tag>..HEAD` で確認したうえで、
リリース版の文字列を名乗らせる。

### scaffold 時に書いた状態記述は、リリースが更新してくれない

**事象:** 「プレリリース」「未リリース」と書かれた README を持つツールが 3 本見つかった。
いずれも実際にはリリース済みで、うち 1 本は **4 回リリースし、Homebrew tap にも載り、
その `brew install` コマンドを README 自身が 2 行下に載せていた**。もう 1 本は
「未リリース。公開後は以下で入ります」と書いた直後に、既に動く brew コマンドを
置いていた。

**なぜ:** リリースチェックリストが見るのは CHANGELOG・バージョン・署名・アーカイブで、
**scaffold 時に書いた散文は誰も見ない**。しかも「まだ出ていない」は書いた瞬間は正しく、
最初のリリースで初めて誤りになる — 書いた本人がその瞬間に立ち会わない種類の腐り方をする。
同種のものとして、README の機能説明が**後で実測して否定された挙動**を宣伝し続けていた例も
あった（別ツールの org profile 行）。

**適用方法:**

- **状態を散文で書かない。** リリース済みかどうかはインストール手順の有無で伝わる。
  版数も書かない（`git tag` が唯一の情報源）
- どうしても書くなら、**リリース手順が触るファイルにだけ書く**（CHANGELOG 等）。
  README の冒頭バナーは誰の手順にも含まれない
- **機械的に検出できる。** 「リリースが 1 件以上あるのに README に
  `未リリース|プレリリース|not yet released` が含まれる」は grep + `gh release list` で
  判定でき、組織横断チェックに足せる

### LICENSE への追記は分類を壊し、通知の分離は配布物への同梱と対で行う

**事象:** org の 5 リポが GitHub 上で「Other」ライセンスと表示されていた。中身は 5 つとも
MIT で、LICENSE の末尾に第三者帰属が追記されていたためテンプレート一致が壊れていただけ
だった。通知を `NOTICE.md` に分離したところ、2 リポで別の欠陥が露見した — **同梱している
コード（Chart.js、highlight.js + Mermaid.js）の帰属が、リリースアーカイブに一度も入って
いなかった**。しかも分離の前例として参照したリポ自身が同じ穴を持っていた。さらに 1 リポの
通知は他プロジェクトからの貼り付け誤りで、無関係な由来を宣言していた。

**なぜ:** GitHub の判定は LICENSE がテンプレートと一致するかだけで決まり、1 行の追記で
「Other」に落ちる。一方、帰属が果たされているかは「リポジトリに置いてあるか」ではなく
**「配布物に入っているか」**で決まる。MIT / BSD は通知の同梱を配布の条件にしているので、
リポジトリに置いただけでは条件を満たさない。この 2 つは逆向きに効く: **分類を直すために
通知を LICENSE から出すと、配布物からも消える。**

**適用方法:**
- LICENSE はテンプレートのまま置き、第三者帰属は `NOTICE.md` 等の別ファイルにする。
  **LICENSE から NOTICE への参照も書かない** — それ自体が追記になって分類を壊す。誘導は
  README に置く。
- 分離と package への同梱は**同じコミットで行う**。順序を分けると、その間のリリースが
  帰属を落とす。
- 検証を構造読みで済ませない。staging は 1 行の長いシェルループで、**`cp` が失敗しても
  後続の `tar`/`zip` は走り、ファイルが入らないまま静かにアーカイブができる**。実際に
  作って中身を一覧する。
- 署名済み `.app` を配る GUI は別扱い。アーカイブは `.app` のみで、通知を並べられない
  （署名バンドルを乱す）。同梱コードを持つなら `.app` の Resources に入れる。
- **「前例」のリポが正しいとは限らない。** 参照した先が同じ穴を持っていた。前例は書式の
  参考にし、正しさは条件（配布物に入るか）で判定する。
- 帰属文は貼り付けで増える。**本文に他プロジェクト名が残っていないか**を確認する。

### リリース中に別エージェントがビルドした: まず凍結し、公開物の出所を証明する — 比較のための再ビルドはしない

**事象:** あるセッションが gem-agent をリリースしている最中（2026-09-13）、別のエージェントが
同じ作業コピー（と同居リポジトリ）で `make build` を実行し、ad-hoc 署名の `dist/<name>` を
書き、その後「自分の出力が公開アーカイブに混入したかもしれない」と申告した。`dist/` は
共有の出力先で、数分の間に 2 つの書き手がそこにいた。

**なぜ重要か:** 構造上は混入しにくい — `make build` は `dist/<name>` に書き、`make package` は
`dist/<name>-darwin-arm64` を自分でビルドして zip にし、もう一方のファイルは読まない。
リリース冒頭の `make clean` はそこにあった物を消す — が、「しにくい」は証拠ではなく、
最初に浮かぶ手（再ビルドして比べる）は残っている証拠を壊す。決着は公開物そのものと、
誰も編集しない記録からつける。

**適用方法:**
- **まず凍結する。** 監査が終わるまで `make clean`・再ビルド・再署名はしない。以下は全て
  読み取りのみ。
- **出所は公開物自身から。** `gh release download` で zip をファイルに落とし、`ditto -x -k`
  で展開し、`go version -m <binary>` を見る: `vcs.revision` がリリースコミットで
  `vcs.modified=false` であること。別コミットや未コミット変更のあるツリーから作った
  バイナリはこれを偽装できない。今回の紛れ込んだビルドは `v0.77.1-2-g93b02e6` を
  埋め込んでおり、リリースコミットより古いコミット — それだけで、リリースの
  `make clean` より前と確定した。
- **同一性は Apple から。** `xcrun notarytool history --output-format json` で提出 id を得て、
  `xcrun notarytool log <id>` の `sha256` を読む。これが Apple が実際に審査した物の
  ハッシュで、公開資産の `shasum -a 256`（パイプせずファイルに保存してから）・ローカル
  zip・tap の formula と一致しなければならない。4 つのハッシュが揃えば決着。zip 内
  バイナリと `dist/<name>-darwin-arm64` の `cmp` が 5 つ目。
- **時系列は誰も編集しない物から。** `git reflog --date=iso`（commit・amend の時刻）、
  `ls -lT dist/`（バイナリ → zip → `.notarized` マーカーの順）、`gh release view --json assets`
  の `createdAt`、紛れ込んだ成果物の mtime。1 つの表に並べる: そのビルドは `make clean`
  より前（消えて、パッケージされていない）か upload より後（無関係）のどちらかで、
  バイナリと zip の間の数秒に入っても別のファイル名に書くだけ。
- **運用上、リリースは作業コピーを占有する。** そのリポジトリのビルドが要る別エージェントは
  自分の clone で作業するか待つ。共有 `dist/` は 2 つの書き手が出会う場所。リリース手順
  そのものが防壁（`make clean && make package`、`verify-release` のマーカー鮮度ゲート）で、
  `go version -m` と notary ログが事後にそれを証明する監査。

### 多数のリポジトリを続けてリリースするスクリプトは、各リポの手順を確かめ、各段を再実行できる形にする

**事象:** 同じ変更を入れた 24 リポジトリを、1 本のスクリプトで順にリリースした（2026-11）。止まったのは 3 回。
(1) main の push の直後にタグを push したら、`! [remote rejected] … (missing necessary objects)` で
拒否された。main は届いていて、タグだけが届いていなかった。(2) lite-rag はリリース用の成果物を
`make package` ではなく `make dist` で作るリポジトリで、`No rule to make target 'package'` で止まった。
(3) zsh で `for a in $assets` と書いたため、3 つのファイル名が 1 つの名前として扱われ、
アップロードが失敗した（shell-scripting の「zsh の変数展開は bash と別物」の型）。

**なぜ:** リリースの手順はリポジトリごとに少しずつ違う。そして一括処理は、途中で止まったところから
やり直せなければ、止まるたびに手で状態を確かめることになる。GitHub がタグの参照を受け付けるのは、
直前の push のオブジェクトが行き渡ってからで、タイミングによっては拒否される。

**適用方法:**
- 流す前に、各リポの Makefile にスクリプトが呼ぶターゲット（`package` / `verify-release` / `brew`）が
  あるかを機械的に確かめる。無いものは別の手順に回す。
- 各段を冪等にする: 既にあるタグは打たない、タグの push は数回再試行する、既にあるリリースは作らない。
  止まったら、その段から再開できる。
- 最初の失敗で止め、どのリポのどの段かを 1 行で出す。成功は各リポで「DONE」と出す。
- スクリプトは bash で書いて bash で実行する（zsh で単語分割に頼らない）。
- 同じ tap など共有の書き込み先を使う処理（`make brew`）は並行させない。

### 「アンカー A から最初の B まで」のスクリプト編集は、B がその節の中にあることを確かめる — そしてリリースのコマンドを空のファイルで走らせない

**事象:** 変更履歴の未リリース部分をスクリプトで書き直していた（「Unreleased の見出しから最初の Documentation の
見出しまでを置き換える」）。未リリース部分には Documentation の見出しが無かった。ファイル中の最初のそれは、
既にリリース済みの 1 つ前の版のもので、編集はその版の見出しと 2 つの節を消した。木はその状態でコミットされ、
タグが打たれ、push された。分かったのは 1 手後で、変更履歴からリリースの本文を切り出すスクリプトが、前の版の
見出しを見つけられずに失敗したときだった。そのスクリプトは別の行で、次のコマンドにつながっていなかったので、
次のコマンドは本文が空のリリースを作った。

**なぜ:** 2 つの文字列アンカーの間の範囲は、2 つ目のアンカーが意図した範囲の中で一意である分しか狭くならない。
「A の後の最初の出現」は、黙って次の節に届く。差分の行数はそれを示さない — 編集は、想定と同じくらいの行を消し、
足していた。そして複数行のシェルの呼び出しは、行をつながない限り、失敗した行の後も続く。

**適用方法:**
- 範囲の編集は、同じ階層の次の見出しで終えるか、書き込む前に、2 つのアンカーの間に見出しが無いことを確かめる。
  変更履歴を編集した後は、版の見出しを一覧してタグと比べる。
- リリースの本文はファイルに生成し、空でないことを確かめ（`test -s`）、その確認にリリースのコマンドをつなぐ。
- 公開したタグは、指していたものを保つ。何が起きたかを述べるコミットで前に向かって直し、リリースの本文は
  タグの打ち直しではなく編集で直す。

## 依存の脆弱性

### govulncheck で判定すべきは、成果物をビルドしたツールチェインである

**事象:** ホストを Go 1.27 に上げた後、wails v2.12.0 の `wails build` が無改変のツリーで
`internal error: package "os" without types was imported from ...` で失敗した。Makefile で `GOTOOLCHAIN=go1.26.4`
に固定するとビルドは通り、シェル（go1.27.3）から実行した `govulncheck ./...` は到達可能な脆弱性なしと報告した。
固定したツールチェインで実行すると、`net/http`・`crypto/tls`・`crypto/x509` の標準ライブラリ脆弱性 10 件
（go1.26.9 / 1.26.10 で修正）が出た。別件で、ある Go CLI の Linux / Windows バイナリは `golang:1.26.2` に固定した
コンテナで、darwin バイナリはホストの go1.27.3 でビルドされていた（2026-10-25 実測）。

**なぜ:** wails CLI は `golang.org/x/tools` v0.30.0 を内蔵しており、その静的解析は Go 1.27 の export data を読めない
——Go 更新後の golangci-lint と同じ失敗である。古い x/tools で作られたツールは次の Go マイナーで壊れ、よくある
逃げ道はビルドを一つ前のマイナーに固定することだ。しかしソースモードの govulncheck は*自分が動く*ツールチェインの
標準ライブラリを判定するので、固定したツールチェインや固定したコンテナイメージは、誰も検査していない標準
ライブラリを出荷する。

**適用方法:**
- 古い Go マイナーに留める必要があるビルドは、その**最新パッチ**に固定し（`GOTOOLCHAIN ?= go1.26.10`、
  `golang:1.26.10`）、理由を Makefile に書き、セキュリティリリースのたびに上げる。
- govulncheck は同じツールチェインで実行する: `GOTOOLCHAIN=<固定版> govulncheck ./...`、または成果物に
  `govulncheck -mode=binary`。
- アップロード前に、**すべての**プラットフォームの成果物で `go version <binary>` を読む。クロスビルド用の
  コンテナはホストのビルドと別のパッチにいることがある。

### 脆弱性スキャナの「到達する」は静的な呼び出しグラフである — 何が露出していたかを書く前に、どの実装が動いているかを実測し、スキャンをパッケージの前提にする

**事象:** あるリリースが、`golang.org/x/net` の HTTP/2 の勧告 5 件を抱えたまま出ていた。`govulncheck` は
「コードが影響を受ける」と報告し、ツールの API への接続を通る経路を示していた。修正リリースの文面は、最初
「勧告は接続から到達可能だった」と書いた。検証者は実測した。ツールのクライアントでリクエストを送ると、HTTP/2 の
フレームはすべて標準ライブラリ同梱の実装が扱い、`x/net` は 1 つも扱っていなかった。ツールは自前の基底
トランスポートを渡しており、認証ライブラリが `x/net` の側を通るのは、それが渡されないときだけだからである。同じ
勧告は標準ライブラリにもあり、後の Go のリリースで修正されている。出荷したバイナリはそれより新しいツールチェーンで
ビルドされていて、露出していなかった。接続を守っていたのはツールチェーンの版で、`go.mod` の下限はそれを要求して
いなかった。別件として、スキャナには専用の make ターゲットが無く、誰も実行していなかった — 修正のコミットは
ターゲットを足したが、最初の形では、それも同じくどこにもつながっていなかった。

**なぜ:** `govulncheck` が示すのは、呼び出しグラフに経路があることで、その経路が通られることではない。実行時に
トランスポートを選ぶライブラリは、両方の枝がグラフに載る。標準ライブラリは自前の HTTP/2 を同梱しているので、
1 つの勧告に住所が 2 つあり、修正も 2 つある — モジュールの版と、ツールチェーンの版である。そして、ターゲットが
あるだけの検査は「覚えていて実行する手順」で、それは飛ばされる種類の手順である。

**適用方法:**
- リリースの文面に露出を書く前に、製品の接続が実際にどの実装を使っているかを確かめる（ローカルのサーバーに対する
  スタックの採取やフレームの計数で足りる）。実測したことと、スキャナの推論とを分けて書く。
- `stdlib` も対象に挙がっている勧告では、`go.mod` の `go` 行を修正済みのリリースまで上げ、公開した成果物を
  ビルドしたツールチェーンを確かめる。出荷したのはソースの木ではなく、そのバイナリである。
- スキャンは、日々の検査ではなくパッケージのターゲットの前提にする。ネットワークが要り、木が変わらなくても
  データベースが動くので、リリース時には許容でき、コミットのたびでは雑音になる。
- それでもモジュールは更新する。影響を受けるコードをビルドから外すほうが、使っていないと論じるより安い。

### x/net の HTTP/2 の勧告を直すのがモジュールかツールチェーンかは、x/net の版と、誰がトランスポートを作ったかで変わる — そして横断の検査は、ソースの木ではなく公開したバイナリを見る

**事象:** あるツールの HTTP/2 の勧告が「ツールチェーン側の話」だと分かったあと（前の項）、同じ SDK を使う別の
7 ツールにも同じ勧告が見つかった。同じ結論は成り立たなかった（2026-11、81 リポジトリの横断検査）。各ツールと
同じ `go.mod` で、ローカルの TLS サーバーにクライアントからリクエストを送り、応答待ちのスタックを採って実測
した。`x/net` v0.38.0 と v0.52.0 ではフレームを `golang.org/x/net/http2` が扱い、v0.56.0 以降を Go 1.27 で
ビルドしたものでは `net/http/internal/http2` が扱っていた。これらのツールは自前のトランスポートを渡して
いないので、認証ライブラリの既定が x/net の `http2.ConfigureTransports` を呼ぶ。そして x/net が標準ライブラリを
呼ぶだけの包みになったのは v0.56.0 からで、それも `go1.27` のビルドタグの下である。5 つのツールでは、直すのは
モジュールで、ツールチェーンをいくら上げても直らなかった。別件として、74 リポジトリの公開済み darwin アセットに
`go version -m` をかけると、12 本が Go 1.26.4〜1.26.5、19 本が 1.27.1 でビルドされており、標準ライブラリの
勧告を 14〜24 件ずつ含んでいた。手元の現行 Go で走らせたソースの検査は、その 1 件も報告しなかった。3 つの
リポジトリは Linux 版を、darwin 版とは別の Go のマイナー版のコンテナでビルドしていた。デプロイ用の Dockerfile
1 つは、`go.mod` が 1.26 を要求しているのに `golang:1.24` を名指ししていて、`go mod download` で止まる状態の
まま気づかれていなかった。

**なぜ:** どの HTTP/2 の実装が動くかは 3 つで決まる。製品が自前のトランスポートを渡すか、x/net の版（自前の
実装か、包みか）、ビルドした Go の版（包みはビルドタグの下にある）。ソースを見る検査はどれも知らない。その
検査が判定する標準ライブラリは、検査を走らせたツールチェーンのもので、何か月も前に、あるいはコンテナの中で
ビルドされたバイナリについては何も言っていない。

**適用方法:**
- 「直すのはツールチェーン」という結論を、ツールからツールへ持ち回らない。依存の組ごとに実測する。ツールの
  `go.mod` を写した 60 行ほどのプログラムで、ローカルのサーバーに対するスタックを採れば足りる。
- 横断の検査では、各リポジトリの最新リリースのアセットを取得して `go version -m` を読み、
  `govulncheck -mode=binary` をかける。それが出荷したものの一覧である。シンボルを落としたバイナリ（`-s -w`）
  では結果を割り引いて読む。パッケージを丸ごと名指しする勧告（`x/crypto/openpgp/*`）は、モジュールが入って
  いるだけで報告される。信じる前に `go list -deps` で、そのパッケージがビルドに入っているかを見る。
- `go` 行は、頼りにしている標準ライブラリのリリースに合わせ、ビルドに使うイメージをすべてそれに結びつける。
  公式の `golang` イメージは `GOTOOLCHAIN=local` なので、`go` 行より低いタグはビルドが止まり、違うタグは同じ
  リリースのタグの下に 2 つ目の標準ライブラリを出荷する。イメージはタグと digest で名指しし、タグ・digest・
  `go` 行を一緒に動かす。
- 指摘を消すために `grpc` を上げると、認証ライブラリがマイナー版をいくつもまたいで連れて上がることがある
  （ここでは v0.9 → v0.18）。リリースノートにそう書き、新しい組を何に対して動かし、何に対しては動かして
  いないかも書く。
- `govulncheck ./...` のゲートが見るのは、実行した OS 向けのビルドだけである。リリースする対象ごとにも
  走らせる（`GOOS=windows GOARCH=amd64 govulncheck ./...`）。OS 専用パッケージの勧告 — ここでは
  `x/sys/windows` — は、macOS の上ではモジュール単位の行にしかならず、ゲートを止めない。
- 件数を数える前に、どの単位の指摘かを読む。モジュール単位の行から作った「バイナリごとの勧告数」は、
  露出の表ではない。標準ライブラリの勧告が 2〜24 件と並んだ 29 本のうち 8 本は、該当する関数を 1 つも
  リンクしていなかった（ネットワークに繋がないツール）。再ビルドがどちらの種類かをリリースノートに書く。
- ゲートにかけるのは `./...` ではなく、リリースが作るビルドである。ビルドタグの下でリリースする cgo の
  ツールや、取り込んだツリーに無関係な Go ファイルが混じるツールでは、そのビルドと同じパッケージ一覧と
  タグを渡す（`govulncheck -tags "$(TAGS)" $(PKGS)`）。素の `./...` は該当する 2 本で読み込みの段階で
  止まった（`swig` が無い・取り込んだバインディングのヘッダが無い）。タグを付けなければ、cgo の橋渡しと
  それが import するものは検査の対象にすら入らない。読み込みに要るのはヘッダで、ビルド済みのライブラリでは
  ない（include ディレクトリだけを置いた複製で実測）。だからゲートはネイティブのビルドより前に走らせられる。
- プラットフォームごとのゲートは、自前の一覧を持たずにビルドの行を写す。同じプラットフォーム変数を回し、
  `go build` の前にある環境の語をそのまま `govulncheck` の前に置く（ビルドが `CGO_ENABLED=0` を付けるなら
  付け、付けないなら付けない）。行末は `|| exit 1` にする。シェルのループの中で失敗したコマンドは、それだけ
  ではレシピを止めない。両方を、`PATH` の先頭に置いた身代わりの `govulncheck` で確かめる。
  `GOOS/GOARCH/CGO_ENABLED` を記録し、1 つのプラットフォームでだけ 3 で終わるものだ。記録が「何を検査したか」
  を、終了が「1 件で全体が止まるか」を示す。書き換える*前に*全ビルドを検査しておく（ここでは 247、すべて
  指摘なし）。ゲートを広げた日がリリースの止まる日にならないようにするためである。届かないもの: コンテナで
  作る他 OS 向けの cgo ビルド。ホストでは読み込めず、`CGO_ENABLED=0` では別のビルドを読むか、何も読めない。
- コンテナで作る cgo のビルドは、そのコンテナの中で、ビルドの直前に、ビルド行と同じ環境（クロス用の `CC` を
  含む）で検査する。コンテナが実行するレシピを `make vuln-linux-native build-linux-native` にする。ビルドに
  要るものが揃っている場所なので読み込め、かかった時間は 1 コンテナあたり 1 分未満だった。検査ツールは版を
  指定して入れ、版をパスに含むファイルターゲットにして `GOPATH/bin` の外に置く。リポ直下を GOPATH にして
  ホストと共有していると、同じ名前の場所にホストのバイナリがすでにあり、make は別 OS 用のそのファイルを
  「最新のツール」と見なす。ファイルターゲットにしておくと、検証もできる: そのパスに身代わりをマウント
  すれば、インストールは走らない。

### Python のロックファイルは推移依存の勧告を黙って溜める — `uv audit` を `make vuln` にして、タグの前に走らせる

**事象:** 直接の依存を上げてリリースした Python の CLI のロックに `uv audit` をかけると、既知の勧告が
23 件出た（urllib3・cryptography・pyasn1・anyio・certifi・idna・pydantic-settings と、開発用の pytest）。
どれも直接の依存ではなく、ロックが古い版を固定し続けていた。`uv lock --upgrade` で制約の範囲内の最新に
上げると 0 件になり、テスト・lint・型検査はコードを変えずに通った（実測）。

**なぜ:** ロックは再現性のために推移依存の版を固定する。直接の依存を一つ上げても、ほかの推移依存は固定
された版のまま残る。Go の `govulncheck` のように、リリースの前提に組み込まれた検査が無ければ誰も見ない。

**適用方法:**
- `make vuln` に `uv audit --frozen --preview-features audit-command` を置き、タグの前に走らせる。指摘が
  あると終了コード 1 で止まる（実測: 古いロックで 1、更新後のロックで 0）。`--frozen` はロックを書き換えずに
  検査する。`uv audit` は現時点で実験的な機能で、`--preview-features audit-command` がその警告を消す。
- 影響範囲を書き分ける。ロックが効くのはリポから `uv sync` した環境（開発者の環境とテスト）である。
  `uv tool install` はインストール時に依存を解決し、ロックを読まない（uv の文書による。実測はしていない）。
- `uv lock --upgrade` の後も勧告が残ったら、ロックが Python の版で分岐していないかを見る。修正版の依存が
  新しいパッチ版の Python を要求すると、`requires-python` がまだ許す古い範囲向けに、uv は脆弱な版を別に
  固定し続ける（実測: soupsieve の修正版は Python 3.11.5 以上を要し、`>=3.11` のロックは 3.11.0–3.11.4 向けに
  2.10 を残した。`uv.lock` に同じ名前が `marker = "python_full_version < '3.11.5'"` つきで 2 行並ぶ）。
  `requires-python` をその版へ上げると分岐が消える。対応範囲を狭める変更なので、版数は minor を上げる。
