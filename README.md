# MirrorRoster — Mirror頂点グループの意味的な左右転送レビュー

[配布ZIPをダウンロード](./MirrorRoster-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Blenderで片側モデルをMirrorモディファイアで複製するとき、頂点グループ名が本来の左右ペアと一致していないと、意図したグループへ重みが渡りません。相手グループが存在せず元名のグループに残る、または意図しない既存名に割り当てられる場合があります。名前が衝突し、保護された既存名があると、単独の改名では修正できないこともあります。

MirrorRosterは **頂点重みを保持し、意味的なグループ役割のMirror転送を揃える有限命名設計ツール**です。Blender実測の名前反転カタログと、各役割に許可された名前候補・変更費・保護を使い、既存名の改名と不足する空グループの追加費を最小化します。重みの再計算、既存グループの削除、元ファイルの改変は行いません。

## すぐ試す

ZIPを展開し、examples/card.pdf、examples/studio/review.html を開きます。Blender 4.3.2で examples/studio/proof.blend を開くと Before、After、Applied の実シーンがあります。頂点グループ名、Mirrorモディファイア、適用後メッシュを確認できます。

Python 3.10以上の標準ライブラリでプラン作成（ネイティブ確認は Blender 4.3.2 の同梱Python、図解の再生成はReportLab）。

```sh
python3 mirrorroster.py examples/studio.json examples/catalog.json my_review
```

新規出力ディレクトリに plan.json と review.html。CLI終了 0=PASS、3=HOLD、1=不正入力/I/O。同名グループを自動削除することはありません。HOLDは許可候補/費用上限内での解が存在しないことを示します。

## 入力

- title、budget（0–200）、vertices（3–64個の重複しない整数座標、Xは1–100の正、Y/Zは-100–100）、faces（1–128の非退化三角面）
- groups（1–12件）：id（英字始まりの英数字とアンダースコア24文字以下）、mirror（意図した相手役割ID、自分自身可、相互対応）、old（既存名または null）、locked（既存名保護）、weights（元頂点ごとの整数0–1000）、choices（1–6の候補 name と cost 0–100）
- 既存名はすべて一意で候補に含め、同名継続は費用0。存在しない役割は元重みが全て0のときだけ指定可能。最終候補名も一意。名前は英字で始まる英数字・空白・ピリオド・ハイフン・アンダースコア40文字以下（末尾空白不可）。
- catalog.json：Blenderの実 flip_name と、反転相手の存在/不在それぞれの実Mirror結果。各候補の native present / absent 一致が前提。

名前候補を評価するとき、意図が相互の左右ペアであれば両者の反転名を一致させます。自分自身へ転送したい中央役割は、名前反転結果が同一、または他の役割にその反転名が存在しない条件を守ります。費用合計→変更数→入力順の名前列で最適化。重みを持たない空役割も対等に検査します。

## 新規合成証拠を作る

自作の manifest を /absolute/work/model.json に用意し、まず実カタログを作成。その測定を渡して計画、ネイティブ証明を新規作成します。

```sh
blender -b --disable-autoexec --python-exit-code 8 --python tests/native.py -- catalog /absolute/work/catalog.json /absolute/work/model.json
python3 mirrorroster.py /absolute/work/model.json /absolute/work/catalog.json /absolute/work/model
blender -b --disable-autoexec --python-exit-code 8 --python tests/native.py -- build /absolute/work/catalog.json /absolute/work /absolute/work model
blender -b --disable-autoexec --python-exit-code 8 --python tests/native.py -- check /absolute/work /absolute/work model
```

既存 proof.blend を上書きしないでください。buildはplan再計算、native flip_name、保存前の実重み・面・転送照合を行います。既存の半メッシュはデータ複製し、既存グループ番号を保持したまま一時名で衝突を避け、最終名を付けて空グループのみ追加。Afterを複製して実際にMirror適用したAppliedも保存。HOLD時はBeforeのみ。

## 主例と実測

studio：8役割中5件の誤配線/不足を0へ。費用7/20、改名4件、空グループ追加1件。Arm.R は保護なので Arm.L の相方にできず、別グループの Spare.L/Spare.R を Pin.L/Pin.R へ移動し、Arm役割はSpareペアを利用。Rightovers を Core に改名し、中央役割の誤転送も解消。重み値は全保持。

Blender 4.3.2実測では Leftovers は Rightovers に反転、Finger.L.001 は Finger.R.001 に反転。一方 Left.003 / Right.003 と単文字 L / R は自分自身。大文字/小文字は区別し、相手が存在しない場合は元グループに重みが残る。numeric は数字付き接尾辞、prefix は相手未作成、case は大文字小文字、both は片側に両方のペアの重みを置いた実測対照。pinned と budget_hold はHOLD。Blender公式マニュアルは通常、鏡側グループを空にしておくことを案内しています。both は特定の合成データでの実観測であり、一般のリグ制作推奨ではありません。

独立全候補直積オラクル537例（250 PASS、287 HOLD）、187,868候補、3,327名前転送成立候補、16不正入力拒否。31名称×相手存在/不在の62実Mirror校正。7 BLEND、17シーン、336頂点行、530重み行、280面行を独立照合。全5 PASS例のMirror適用済みメッシュも評価結果と一致。

```sh
bash tests/verify_release.sh /absolute/new_proof_directory
```

[Blender公式 Mirror modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/mirror.html) と [bpy.utils.flip_name](https://docs.blender.org/api/current/bpy.utils.html#bpy.utils.flip_name)。SkinTally（重み量子化）、UVNameDock（UV役割名）、RigLatch（骨対応）とは別の頂点グループの既存名と実Mirror転送の整合性に限定します。普遍的な新規性・需要の確認ではありません。

## 制限

正のX側だけの合成三角面メッシュ、X Mirror、merge/clip/bisectなし、外部Mirror Objectなし。実際の骨名・Armature・他モディファイア・シェイプキー・頂点グループ参照アニメーション・左右の重み正規化・面向きやUV等は扱いません。既存リグのグループ名を変更すると依存参照が変わり得るため、本作の新規合成証明と実リグの適用は区別してください。実アプリのバックグラウンド評価・Apply・保存再読込みを確認。GPU表示や実端末、別バージョンは未検証。図解PDFは実測座標と重みから作成。

MIT・全データ自作合成。
