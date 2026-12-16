# Academic Slides

[English](README.md) · **日本語**

Academic Slidesは，**[Codex](#codexに導入する)** と **[Claude Code](#claude-codeに導入する)** の両方で使える研究発表用のスキルです．ゼミや学会，卒論・修論の審査に向けて，PowerPointで編集できるPPTXや，図を動かしながら説明できる発表者ツール付きのHTMLを作成できます．

**[日本語デモを開く](https://mare-cmd.github.io/academic-slides/ja.html)** · [グラフを操作する](https://mare-cmd.github.io/academic-slides/ja.html#3) · [English demo](https://mare-cmd.github.io/academic-slides/)

[![グラフを表示中の発表者画面．次のスライド，発表者ノート，タイマー，全5枚の一覧を表示](assets/presenter-ja.png)](https://mare-cmd.github.io/academic-slides/ja.html#3)

## ブラウザーで試す

標本点の間隔を半分にすると，線形補間の誤差はどう変わるでしょうか．全5枚の講義例で発表の流れを試せます．デモはCodexやClaude Codeをインストールせずにブラウザーで試せます．

1. [3枚目](https://mare-cmd.github.io/academic-slides/ja.html#3) でスライダーを動かして，分割数を2から4に変えてみてください．最大誤差が0.0625から0.015625に減ります．
2. 4枚目の表で別の分割数を選び，1枚戻ってグラフの変化を確認します．
3. **P** キーで発表者ツールを開きます．一覧から開始ページを選び，**投影画面を開く** を押します．必要に応じてこのページのポップアップを許可してください．

プロジェクターを使うときはディスプレイを「拡張」に設定し，投影用のウィンドウをプロジェクター側へ移して **F** キーで全画面にします．手元の画面でノート，次のスライド，経過時間を確認できます．

左右の矢印キーでページを移動できます．発表者画面では **1〜9** で指定のページに移動し，**P** で通常表示に戻れます．[日本語版](https://raw.githubusercontent.com/mare-cmd/academic-slides/main/docs/ja.html) または [英語版](https://raw.githubusercontent.com/mare-cmd/academic-slides/main/docs/index.html) をHTMLファイルとして保存すると，オフラインでも使えます．

> **資料を配布するときの注意**
>
> HTMLを渡すと，受け取った人はソースから発表者ノートを読めます．ノートを公開しない場合は，通常表示でブラウザーのヘッダーとフッターをオフにしてPDFに印刷し，配布前に各ページを確認してください．

## Codexに導入する

Gitを使って [Codexのユーザー用スキルフォルダー](https://learn.chatgpt.com/docs/build-skills) にリポジトリを複製します．直下の [SKILL.md](SKILL.md) がスキルの入口です．同名のスキルを導入済みの場合は，重複して読み込まれないように使用する方を一つに絞ってください．

```powershell
git clone https://github.com/mare-cmd/academic-slides.git "$HOME/.agents/skills/academic-slides"
```

スキルが一覧に出ない場合はCodexを再起動します．元の資料を添付して，次のように依頼してください．

**HTMLでゼミ資料を作る**

```text
$academic-slides 添付の進捗報告をもとに，発表時間7分のHTMLスライドを作って．
図はオフラインで表示できるようにし，各ページに発表者ノートを付けて．
式の導出は補足にまとめ，資料だけでは裏付けられない主張があれば指摘して．
```

**PowerPointを改訂する**

```text
$academic-slides 添付のPowerPointを卒論審査用に改訂して．
スライドマスター，既存のノート，手作業で調整した図は残して．
新しい数式はIguanaTeXを使い，利用できない場合は貼り付け用のTeXと挿入位置を示して．
```

## Claude Codeに導入する

このPCのすべてのプロジェクトで使うには，ターミナルで次のコマンドを実行します．[Claude Codeの個人用スキルフォルダー](https://code.claude.com/docs/en/skills#choose-where-skills-load)に，[SKILL.md](SKILL.md)とテンプレートがまとめて保存されます．

```powershell
git clone https://github.com/mare-cmd/academic-slides.git "$HOME/.claude/skills/academic-slides"
```

特定のプロジェクトだけで使う場合は，保存先を `.claude/skills/academic-slides` に変えて，プロジェクトのルートフォルダーで実行します．

元の資料があるフォルダーでClaude Codeを起動し，`/skills` の一覧に `academic-slides` があるか確認します．表示されなければ `/reload-skills` を実行してください．次の例のファイル名を自分の資料に合わせて，Claude Codeの入力欄に貼り付けます．

**HTMLでゼミ資料を作る**

```text
/academic-slides report.md をもとに，発表時間7分のゼミ資料を talk.html にまとめて．
図はオフラインで表示できるように埋め込み，各スライドに発表者ノートを付けて．
```

**PowerPointを改訂する**

```text
/academic-slides draft.pptx を卒論審査用に改訂して，defense.pptx に保存して．
スライドマスター，発表者ノート，手作業で調整した図は残して．
新しい数式はIguanaTeXを使い，利用できない場合はTeXと挿入位置を示して．
```

## 出力形式と必要な環境

| 形式 | 編集できるもの | 必要な環境 |
| --- | --- | --- |
| [HTML](references/html.md) | 本文，発表者ノート，操作できる図を1ファイルに収録 | ブラウザー．デモにはサーバーの起動や外部ライブラリの導入は不要です． |
| [PowerPoint](references/pptx.md) | 使用するツールに応じて，テキスト，グラフ，表などをPowerPoint上で編集可能 | PPTXを作成・編集できるツール．TeXで数式を再編集する場合は [IguanaTeX](https://www.jonathanleroux.org/software/iguanatex/) とTeX環境を用意します． |

スキルには作成手順とテンプレートが含まれます．PowerPointやアドインは自動でインストールされません．[PptxGenJSで4枚を作る例](slide_patterns.md) と [発表の組み立て方](content_guidelines.md) も参照できます．

## フォント

**フォントは自由に変更できます．** CodexやClaude Codeに「日本語の見出しだけ游ゴシックにして」のように依頼すれば，指定した箇所だけ変更できます．テンプレートや提出先の規定がある場合は，そちらを優先します．

PowerPointとHTMLの[既定のフォント](SKILL.md#design-and-verification)は，日本語の本文・見出しがゴシック体，図・グラフ内の英数字と表の数値が **DejaVu Serif**，図表内を含む数式全体が **Computer Modern** です．例えば，表の見出しの $h^2/4$ は Computer Modern，その下の数値 0.0625 は DejaVu Serif で表示します．

作例を自分で編集する場合は，[HTML](docs/ja.html)のCSS変数 `--sans`（本文・見出し），`--data`（図表の英数字），`--math`（数式）を変更します．[PowerPointの作例](slide_patterns.md)では，本文・見出しの `fontFace` と，図表用の `data`，数式用の `math` を変更できます．

HTMLの作例には両書体の一部の文字を埋め込んでいます．PowerPointでは，発表用のPCでフォントが使えるか，数式が正しく表示されるかを確認してください．

## 謝辞とライセンス

[Gabberflast氏のacademic-pptx-skill](https://github.com/Gabberflast/academic-pptx-skill/tree/9f2b703ffe8d1449851617665ab1ffb3516d54ac) をもとに，CodexとClaude Codeでの利用手順，発表者ツール付きの単体HTML，英語と日本語の作例，IguanaTeXを使った数式の扱いを加えた独立版です．元の参考PDFはリンク先のプロジェクトで参照できます．

[MITライセンス](LICENSE) に元の著作権表示を残しています．埋め込みフォントには各HTMLの `font-licenses` 内に記載された利用条件が適用されます．テンプレートを再利用するときも表記を残してください．
