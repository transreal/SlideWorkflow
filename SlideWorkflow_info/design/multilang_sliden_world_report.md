# 多言語 Sliden ワールド 改修の報告 v0.2 (2026-11-22)

`multilang_sliden_world_handoff_v0_1.md` への返事。RapterLake の Claude Code が書いた。

- 多言語の仕組みを作り、**VRChat の実機 (PC、Build & Test) で段を積んだ mp4 の言語の切り替えまで動いた** (§3)。
- 所有者の指示で、**既存の Gallery (NCG Gallery) にも同じ改修を入れた**。ワールド ID はそのままなので、アップロードすると今の NCG Gallery が更新される。普通の 16:9 の mp4 もボットの今の操作もそのまま使える (§0.2)。
- まだのこと: クライアント 2 つでの確かめ、Quest、既存 Gallery のアップロード (§6)。

## 0. どこを変えたか

### 0.1 2 つのプロジェクト

| プロジェクト | 中身 | ワールド ID (シーンの `blueprintId`) |
|---|---|---|
| `C:\Users\RapterLake\Unity\vcc\Gallery` | **既存の NCG Gallery を更新するもの** | `wrld_394525f6-914f-41d5-a5e5-132603865671` (元のまま) |
| `C:\Users\RapterLake\Unity\vcc\Gallery MultiLang` | 最初に作った試験用の複製 | `wrld_46857bb5-40fc-46ac-a610-5c369643e154` (一度 ID を空にした後、所有者のアップロードで付いたもの。別のワールド) |

- 2 つのプロジェクトの `Assets/MultiLangSliden/` の中身 (スクリプト・シェーダー) は同じ。U# のプログラムアセットとマテリアルは各プロジェクトで作り直した。
- 既存 Gallery のシーンの改修前の控え: `C:\Users\RapterLake\Unity\vcc\Gallery\Day.unity.before-multilang-20261122.bak` (Assets の外なので Unity は読み込まない)。今日の朝の控え `Gallery - コピー` もそのまま。

### 0.2 既存 Gallery の互換性

- 変えたのは次の 3 つだけ。それ以外のシーンの中身は改修前と同じ:
  1. Sliden のスクリーン 18 枚のマテリアルを `MultiLangSlidenScreen` に差し替えた (prefab のオーバーライド)。
  2. 有効な Sliden のスクリーンの下に言語のパネルを足した (Sliden のルートの子)。
  3. シーンの一番上に `MultiLangSliden` (言語の選択・キー操作・音声) を足した。
- 普通の 16:9 の mp4 と、Sliden の待機・エラーの絵は、今までどおり全面に出る (段の数は縦横比から決まり、16:9 なら 1 段)。
- ワールド名・ワールド ID・ボットの入室の仕方は変わらない。ボットの今のページ送り (画面の `>` ボタンのクリック) もそのまま使える。パネルはスクリーンの下 10 cm に離して明るい色にしたので、ボットの「暗い灰色の四角」の検出とは紛れにくい。
- シーンの差分を改修前の控えと比べた。消えた行は 8 行で、すべて書き換えの副作用: パネルを足した 3 つの Sliden の `m_AddedGameObjects: []` (足したパネルが入った) と、iwaSync3 のプレイリストのオーバーライド 1 件 (Unity が並べ替えて同じ prefab の別の位置に移っただけで、値 `mode: 1` = Live は残っている)。

### 0.3 足したもの (`Assets/MultiLangSliden/`)

- `Shaders/MultiLangSlidenScreen.shader` と `Materials/MultiLangSlidenScreen.mat`
- `Scripts/MultiLangLanguageSelector.cs` (言語の選択)、`Scripts/SlidenKeyControl.cs` (キーでページ送り)、`Scripts/NarratorAudio.cs` (第 2 段階の音声。既定では何もしない)
- `Editor/MultiLangSlidenSetup.cs`: メニュー「Tools > MultiLang Sliden」。シーンの組み立て・シェーダーの自己テスト・ワールド ID の切り離し。何度実行してもよい (インスペクタに書いた名前は引き継ぐ)。ワールド ID は「Detach World ID」を選んだときだけ消す。
- Sliden のスクリプト・シェーダー・prefab・マテリアルは**1 つも書き換えていない**。

## 1. 調べてわかったこと (handoff と違う点)

RapterLake の Gallery の Sliden は、handoff が調べた v2.5.0 より古い版だった。

| | handoff (§1) | RapterLake の Gallery |
|---|---|---|
| 動画プレイヤー | `VRCAVProVideoPlayer` | **`VRCUnityVideoPlayer`** (Unity の動画プレイヤー) |
| ページ数 | 長さの切り捨て | **`Mathf.Round(長さ)`** (四捨五入) |
| シェーダー | ガンマを直す | ガンマの補正なし (`_MainTex` をそのまま出す) |
| 画面への絵の渡し方 | — | 隠しの `Offscreen` に動画を出し、その絵を各スクリーンの `material.SetTexture("_MainTex")` に配る |

- シーン `Day.unity` には Sliden が 6 つある。**シーンで有効なのは 2 つだけ**:
  - `Presentation Room/Sliden` (発表室の壁のスクリーン。ボットが使うもの)
  - `Gallery/Sliden Gallery`
  - 無効: `Presentation Room/Sliden sub`、`Gallery/Sliden Gallery Sub`、`Garden/Sliden Garden`、`Garden/Sliden Garden Sub`
- 各 Sliden にスクリーンが 3 枚ある (`MainScreen`、手元のタブレットの `LocalScreen`、話し手のタブレットの `SpeakerScreen`)。6 × 3 = 18 枚すべてを多言語用のマテリアルにした。
- SDK 3.8.0 には `VRCPlayerApi.GetCurrentLanguage()` (static) と `OnLanguageChanged(string)` がある。ClientSim でも使える (ClientSim の設定の言語。既定は `en`)。
- ライセンス: プロジェクトには Sliden 本体のライセンス文は同梱されていない (`Icons/` のアイコンの Apache ライセンスだけ)。Sliden のファイルは改変していないので、改変物の配布の問題は起きない。BOOTH の規約は所有者が念のため見てほしい。

## 2. 作ったもの

### 2.1 シェーダー (`MultiLangSliden/Screen`)

- `SlidenScreenShader` の写しに段の選択を足した。段の数 K はテクスチャの縦横比から決める:
  `r = 高さ / 幅 × 16/9`、`K = round(r)`。ただし **r が整数から 0.1 より離れていたら K = 1** (handoff の式に足した条件。1:1 や 4:3 の絵、縦長の動画を誤って切らないため)。
- 上の段が段 0。`uv.y = (uv.y + (K − 1 − t)) / K` を `_MainTex_ST` を掛ける**前**に当てる。段の境目で隣の段がにじまないよう、v を段の内側に半テクセル詰める。
- 出す段 t の決め方:
  - マテリアルの `_Track` が 0 以上ならそれ (例: 常に英語を出すモニターを作るとき)。
  - 既定 (`_Track = -1`) は**大域のシェーダー変数 `_Udon_MultiLangSlidenTrack`**。`MultiLangLanguageSelector` が手元で `VRCShader.SetGlobalFloat` で入れる (同期しない)。
  - handoff の「スクリーンの Renderer ごとに `renderer.material.SetFloat`」ではなく大域変数にした。18 枚とタブレットに 1 回で効き、`Screen.cs` の `renderer.material` の複製と同じものを掴めているかを気にしなくてよい。
- 上下が反転するプレイヤー用に `_FlipTrackOrder` (オンにすると下の段が段 0) を付けた。マテリアルは 1 つなので、直すならそれ 1 か所。

### 2.2 言語の選択 (`MultiLangLanguageSelector`)

- 最初の段: VRChat の UI の言語で決める (`ja` → 段 0「日本語」、`en` → 段 1「English」、どちらでもなければ段 0)。`ja-JP` のような形も先頭一致で拾う。
- 人がボタンを押したら、それ以降は UI の言語を変えても追わない。
- 段のラベル・言語コードはインスペクタで変えられる (段 2・3 用の `SelectTrack2/3` もある)。
- 言語のパネル (ワールド空間の Canvas + `VRCUiShape` + Button。押すと `SendCustomEvent("SelectTrack0/1")`):
  - `Presentation Room/Sliden` と `Gallery/Sliden Gallery` のスクリーンの**下の中央** (スクリーンの下端から 10 cm 下)。Sliden のルートの子なので、Sliden が無効ならパネルも出ない (`Garden/Sliden Garden` にも付いているが今は無効)。
  - **スポーン地点のパネルは所有者の指示で外した** (当面なし)。付け直すときはバッチの `-mlsSpawnPanel` (腰の高さに 30° 傾けた案内台)。
  - 選ばれている方のボタンが青くなる。
  - **パネルは明るい色にした**。ボットはスクリーンを「暗い灰色 (#313131) の四角」として探すので、暗いパネルをスクリーンの近くに置くと見間違える恐れがあるため。
  - ボットはパネルに近づかなくてよい。
- 文字は旧 UI の `Text` + `NotoSansCJKjp-Bold.otf` (シーンで既に使われているフォント)。

### 2.3 キーでのページ送り (`SlidenKeyControl`、`MultiLangSliden/SlidenKeyControl`)

- 使えるのは「デスクトップ (`!IsUserInVR()`) で、表示名が `Operator Names` にある人」だけ。`Allow Instance Owner` を入れるとインスタンスの所有者も使える。`Operator Names` には所有者が 2 名 (ボットと所有者) を登録済み。両方のプロジェクトに同じ名前が入っている。
- ページ送りは `Sliden.NextPage()` / `PrevPage()` / `Load()` を呼ぶだけなので、画面のボタンを押したのと同じに同期される。
- 対象の Sliden: 操作する人から 40 m 以内で一番近い**有効な** Sliden。見つからなければ `Presentation Room/Sliden`。

| キー | 働き |
|---|---|
| テンキー 6 | 次のページ |
| テンキー 4 | 前のページ |
| テンキー 5 | URL の枠を 1 番にする |
| テンキー 9 / 7 | URL の枠を 1 つ進める / 戻す (20 の次は 1) |
| テンキーの Enter | 選んでいる枠の URL を読む (`Sliden.Load`) |

- URL の枠は handoff の案のとおり採った: `https://transreal.sakura.ne.jp/cn/ml/slot01.mp4` ～ `slot20.mp4` (20 枠)。
  - n 番の枠を読ませる手順: テンキー 5 → テンキー 9 を (n − 1) 回 → テンキーの Enter。枠の番号はワールド内に表示しない (ログに出るだけ)。この手順なら表示を読まなくても決まった番号になる。
- テンキーは VRChat のデスクトップの既定の操作には割り当てられていないはず (WASD・矢印・Space・Shift・C・Z・V・Esc・F1〜F8 の組み合わせなど)。**実機でぶつからないかはまだ確かめていない**。
- ボットは仮想キーのテンキーのコード (VK_NUMPAD4/6/5/7/9 と、拡張フラグ付きの Enter) を送ってほしい。NumLock が切れているとテンキーが矢印キーとして届き、アバターが動く恐れがある。

### 2.4 人ごとの音声 (`NarratorAudio`、第 2 段階)

- `Narrator Names` (表示名) と `Narrator Tracks` (その人が話す段) を並べて持つ。手元の段と同じ段の話し手は Far 60 m・Gain 15、別の段の話し手は Far 0。言語を選び直したときと `OnPlayerJoined` で掛け直す。名簿に無い人には何もしない。
- **名簿は空なので、今は何もしない**。2 体目のボットができたら名簿を入れて、2 クライアントで「片方だけに効く」かを確かめる。
- 注意: ワールドには `udonmic` (マイク) もあり、話し手の声の距離を変える。同じ人を両方で扱うとぶつかるかもしれない。

### 2.5 字幕の板

やっていない (handoff でも「後で決める」)。

## 3. 確かめたこと

### 3.1 エディタ (バッチモードの Unity)

`MultiLangSlidenSetup.Batch` を 2 つのプロジェクトで流し、毎回終了コード 0。

- UdonSharp のコンパイル: プロジェクトの 136 本すべて通った。
- シーンの検証: Sliden 6 つのスクリーン 18 枚がすべて新しいマテリアル、Udon の中身が付いている、パネルのボタンすべてが言語の選択に配線済み (スポーンなしで 6 個)。
- シェーダーの自己テスト (`Graphics.Blit` で描いて画素を読む)。10 項目すべて合格:
  - 2 段 (1920×2160): 段 0 → 上、段 1 → 下。段 5 → 段 1 に丸める。段の上端・下端の行に隣の段がにじまない。
  - 3 段 (1920×3240): 段 1・2。
  - 普通の 16:9 (1920×1080)・Sliden の待機の絵 (1280×720): どの段でも全面。
  - 正方形 (1024×1024): 切らずに全面。
  - マテリアルの `_Track` が大域の値より優先される。`_FlipTrackOrder` で向きが入れ替わる。
- 配置: 発表室・Gallery のパネルを描いて確かめた (既存の音響パネルや Sliden の再読み込みボタンと重ならない)。

### 3.2 VRChat の実機 (PC、Build & Test、クライアント 1 つ、Gallery MultiLang)

- ワールドが読み込まれ、Udon が止まらない (halted・例外なし)。
- VRChat の UI の言語が `ja` のとき「日本語」が選ばれて青くなる (`GetCurrentLanguage` → `VRCShader.SetGlobalFloat` → ボタンの色、まで動いた)。
- `[SlidenKeyControl] keyboard control enabled for …` が出て、`Operator Names` の照合とデスクトップの判定が通った。
- Sliden の待機の絵 (16:9) が切れずに全面に出る。
- 見本の `langdeck_multilang.mp4` (手元の HTTP サーバーから) を読ませ、「日本語」で「題 / 日本語の文です」、「English」で「Title / This is English」、2 ページ目も「二枚目 / This is English」と、**言語の切り替えとページ送りの後の表示が正しかった**。上下の反転は無し (PC)。

### 3.3 まだのこと

- クライアント 2 つ: 片方が「English」を押しても、もう片方は「日本語」のままか。ページが両方で同じになるか。
- キーで送れるのが「操作してよい人」だけか。テンキーが VRChat の操作とぶつからないか。
- 普通の 16:9 の mp4 (例 `https://transreal.sakura.ne.jp/cn/38.mp4`) が全面に出るか (エディタでは確かめ済み)。
- 既存 Gallery のプロジェクトでの Build & Test。
- Quest。

## 4. handoff §4 への答え

- **ワールド名・ワールド ID・公開範囲**:
  - 既存 Gallery を更新するなら、ワールド名・ID (`wrld_394525f6-914f-41d5-a5e5-132603865671`)・公開範囲・グループのインスタンスの作り方は今までと同じ。ボットの `WorldJoinSpec.world = "NCG Gallery"` もそのままでよい。
  - 別のワールドとしては `Gallery MultiLang` (`wrld_46857bb5-40fc-46ac-a610-5c369643e154`) がある。こちらを使い続けるなら、名前は `NCG Gallery` と取り違えないものにする。ボットのワールド名の照合 (`find_text`、似ている度合い 0.8 以上で数字が同じなら一致) で、案の `NCG Multilingual Gallery` は似ている度合い 0.63 なので取り違えない。`NCG Gallery ML` は 0.88 なので取り違える。数字を足す (例 `NCG Gallery 2`) のでも取り違えない。
- **キーの割り当て**: §2.3 の表のとおり。URL の枠は採った (`slot01.mp4` ～ `slot20.mp4`)。
- **シェーダーの段の向き**: このワールドの Sliden は Unity の動画プレイヤーなので、AVPro の上下反転は起きない。PC の実機で反転なしを確かめた。Quest は未確認。反転していたら `Assets/MultiLangSliden/Materials/MultiLangSlidenScreen.mat` の `_FlipTrackOrder` をオンにする。
- **言語のボタン・手元用スクリーンの位置**: §2.2。ボットは近づかなくてよい。手元用の小さいスクリーンは足していない (Sliden のタブレットの画面も多言語になっている)。
- **音声の第 2 段階**: 仕組みだけ置いた (§2.4)。実機の結果はまだ無い。
- **Quest の再生**: 未確認。見本は H.264 Constrained Baseline、レベル 5.1、1920×2160、30 fps。
- **mp4 の形 (§2.1) への要望**: 段の形はそのままでよい。1 点だけ:
  - このワールドの Sliden は**ページ数 = 長さの四捨五入**。見本は 2.97 秒なので 3 ページになり、3 ページ目は 2 枚目と同じ絵になる (2 枚のつもりなら 1 ページ余る)。N 枚なら長さを N 秒 (N − 0.5 ～ N + 0.5 秒) にしてほしい。普通の (1 段の) mp4 も同じ作り方なら、同じことが起きているかもしれない。

## 5. STRIXHALO128 側への頼み

MyPackages のファイルは触っていない。必要なら次をそちらで:

- ボット (`VRCRealtime_sliden.py`): ページ送りを `>` ボタンのクリックからテンキー 6 / 4 に替える (今のクリックも使えるので、急がなくてよい)。URL の枠を使うならテンキー 5・9・Enter。
- 入室 (`VRCRealtime_worldjoin.py`): 既存の NCG Gallery を更新するなら変更不要。別のワールドを使うなら `WorldJoinSpec.world` に新しい名前を渡せるようにする。
- 登録 (`iSWMultiLangUploadStep`): 枠を使うなら `.../cn/ml/slotNN.mp4` に置く。

## 6. 所有者がすること

1. Unity Hub か VCC で `C:\Users\RapterLake\Unity\vcc\Gallery` を開く。
2. Build & Test で §3.3 を確かめる (できればクライアント 2 つ)。見本の mp4 は手元の HTTP サーバーから `http://127.0.0.1:8000/langdeck_multilang.mp4` で渡す。
   - RapterLake の `python` は Microsoft Store のスタブなので `python -m http.server` は使えない。Node で Range 要求 (シーク) に応える小さなサーバーを使う (`Gallery MultiLang\Tools\serve_range.js`。`node serve_range.js <フォルダ> 8000` で、127.0.0.1 と ::1 だけで待ち受ける)。
3. 今の NCG Gallery にアップロードする (ワールド ID はそのまま)。
4. Quest 用にビルドして 1920×2160 の再生を確かめる。
5. `Gallery MultiLang` のワールドを使い続けるなら: ローカルのテストで VRChat が「untrusted URL … the domain needs to be added to the world's **Video Player Allowed Domains** list on the website」と出している。今の NCG Gallery で `transreal.sakura.ne.jp` を登録しているなら、新しいワールドにも VRChat のサイトで同じ登録をする (ワールドの設定は引き継がれない)。登録が無いと、「Allow Untrusted URLs」を入れていない人にはスライドが出ない。既存の NCG Gallery を更新するだけならこの作業は要らない。

やり直すとき: メニュー「Tools > MultiLang Sliden > Set Up Open Scene」でパネル・キー操作・言語の選択を組み直せる (名前の欄は引き継ぐ。ワールド ID は消さない)。「Shader Self Test」でシェーダーの自己テストだけを走らせられる。

## 7. これから (今回は手を付けていない)

- **ワールド内の各種の表示の言語の切り替え** (案内の板・ポスター・ボタンの文字など)。所有者の方針で、今回はまだやらない。やるときの足場:
  - 言語の選択は大域のシェーダー変数 `_Udon_MultiLangSlidenTrack` を持っているので、絵の表示はシェーダーで同じ仕組みが使える (段を積んだ画像、または言語ごとの画像)。
  - Udon の表示は `MultiLangLanguageSelector.listeners` に登録すると、言語が変わったときに `MultiLangTrackChanged` が届く (`GetTrack()` で今の段が取れる)。文字の差し替え用の小さなスクリプトを足せばよい。
- 字幕の板 (§2.5)、人ごとの音声の実機での確かめ (§2.4)。


## 8. STRIXHALO128 側の対応 (2026-11-22、STRIXHALO128 の Claude Code が追記)

§5 の頼みへの返事。MyPackages 側だけを変えた (未コミット)。

- **ページ数 (§4 の要望)**: `SlideDeckExportVideo` の末尾の重複を 30 フレームから 8 フレームにした。長さ = 枚数 + 0.23 秒なので、四捨五入 (このワールド) でも切り捨て (Sliden v2.5) でも枚数どおり。ボットの動画の取り出しは、末尾 30 (今までの mp4) と 8 の両方を読む。
- **ボットが読ませる URL**: 登録簿の `multiLangUrl` (段重ねの mp4) があり、ボットの VRChat が多言語ワールドにいるときだけ、それを Sliden に入れる。ワールドは VRChat の `output_log_*.txt` の最後の `Joining wrld_…` で判定し、一覧は `wrld_394525f6-…` (NCG Gallery) と `wrld_46857bb5-…` (Gallery MultiLang)。ほかのワールドでは今までどおり 16:9 の mp4。ボット自身のスライド画像はいつも 16:9 から取る。
- **ページ送り**: 今の `>` ボタンのクリックのまま (テンキーは使っていない)。URL の枠 (`cn/ml/slotNN.mp4`) も使っていない (ボットは URL を貼り付ける)。
- **段の言語の指定**: 指示セルの `MultiLangTracks: ja, en` (上の段から)。`MultiLangURL:` を書かなければ `SlideURL:` の名前に `_multilang` を足した URL (例 `cn/38_multilang.mp4`)。作成パレット「言語の設定」に見本「多言語ワールド: 日本語 / 英語を参加者が切り替え」を足した。
- **発表の始め**: 多言語ワールドで段重ねの mp4 を読ませたときは、チャット欄に「スクリーン下のボタンで 日本語 / English を選べます」を 1 回出す。
- まだのこと: 2 クライアントでの確かめ、Quest での 1920×2160 の再生、テンキー送り、人ごとの音声 (第 2 段階)。
