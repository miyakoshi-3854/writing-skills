# writing-skills

PR と issue を、忙しくて文脈を共有していない人が読める形で書くための、Claude Code の skill です。

## 何が変わるか

やったことを並べた本文では、なぜ要る変更で、何が嬉しいのかが読み手に伝わりません。

> 日付の選択を標準の入力欄に置き換えた。ライブラリを削除した。

この skill は、冒頭を「したいこと → やったこと → 得られること」の順で書きます。冒頭だけ読んで帰る人にも、やる価値のある変更かどうかが分かります。

> 日付の選択を、キーボードだけでも操作でき、更新の止まったライブラリに頼らない形にしたい。
> この PR では、日付の選択をブラウザ標準の入力欄に置き換え、ライブラリを外した。読み込む量が 98 KB 減り、キーボードで日付を選べるようになる。

そのあとに、判断の理由、引き換えに悪くなること、確かめたこと、確かめていないことが続きます。

## 入っている skill

| skill | 何をするか | 呼び方の例 |
|---|---|---|
| [writing-pr](skills/writing-pr/SKILL.md) | PR のタイトルと本文を書く。本文で言い切ったことに、確かめが対応しているかを突き合わせる | 「PR 書いて」「PR の説明を直して」「本文を差分に合わせて」 |
| [writing-issue](skills/writing-issue/SKILL.md) | issue を書く。先に今のコードを調べ、決めることを答えられる問いにして人に返す | 「issue 書いて」「これ issue にしておいて」「決めることまとめて」 |

2 つはつながっています。issue に書いた「なぜ要るか」が、PR の冒頭の 1 文目になります。何を作るかの判断は issue に、どう作ったかの判断は PR に書きます。

## 考え方

- **冒頭だけ読めば分かる。** なぜ要るか、何をしたか、何が得られるか、どこを見ればよいか
- **分かっていることは言い切り、分かっていないことは言い切らない。** 確かめていないことを、確かめたように書かない。まだ見ていない結果は「〜のはず。まだ見ていない」と書く
- **決めるのは人。** 決まっていないことを Claude が埋めない。番号を振った問いにして返す
- **やっていないことは、隠さず名前を付けて書く。** 「確かめていないこと」「この PR でやらないこと」「引き換えに変わること」を、「備考」にまとめない
- **書くことが無い見出しは立てない。** 同じことを 2 回書かない。色を 1 か所直す PR は、2 文で足りる

## issue は途中で止まってよい

issue は、まだ何も決まっていない段階で起票することが多く、1 回で書き終わるとは限りません。writing-issue は、次のどこで止まってもよいように書きます。

1. 起票だけして止まる（検討はあとでする）
2. 検討事項の一部だけが決まる
3. 全部決まり、実装に進む
4. やらないと決めて閉じる

どこで止まっても、冒頭を読めば今どこまで決まっているかが分かります。同じ 1 本の issue がこの順に進む様子を、[例](skills/writing-issue/references/examples.md) に書いてあります。

## 例

架空の変更で書いた本文の例です。

- [PR の例](skills/writing-pr/references/examples.md): 新機能、リファクタ、不具合の直し、小さな変更
- [issue の例](skills/writing-issue/references/examples.md): 小さな不具合、検討が要る、作業、親

## 入れ方

### npx で入れる

[skills](https://github.com/vercel-labs/skills) のコマンドで入れられます。入れる skill と置き場は、途中で聞かれます。

```bash
npx skills add miyakoshi-3854/writing-skills
```

置き場を先に決めるときは、オプションを付けます。

```bash
# いまのプロジェクトの .claude/skills/ に入れる（チームで使うとき。入ったフォルダを commit する）
npx skills add miyakoshi-3854/writing-skills --project

# 自分のすべてのプロジェクトで使う
npx skills add miyakoshi-3854/writing-skills --global

# 片方だけ入れる
npx skills add miyakoshi-3854/writing-skills --skill writing-pr
```

### 手で写す

skill のフォルダを、`references/` ごと写します。

```bash
git clone https://github.com/miyakoshi-3854/writing-skills.git
cp -R writing-skills/skills/writing-pr writing-skills/skills/writing-issue ~/.claude/skills/
```

チームで使うときは、同じ 2 つのフォルダを、リポジトリの `.claude/skills/` に置きます。

## リポジトリごとの決まり

skill には、特定のプロジェクトの決まりは入っていません。リポジトリにある決まり（`CLAUDE.md`、`CONTRIBUTING.md`、PR や issue のテンプレート）と、最近の PR・issue に合わせて書きます。

次のようなことは、リポジトリの `CLAUDE.md` に書いておくと、skill がそれに従います。

- タイトルの頭に付けるもの（`fix(scope):`、`【検討】` など）
- 決まっていないことを、誰に持ち上げるか

## License

MIT
