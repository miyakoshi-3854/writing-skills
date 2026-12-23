# writing-skills

A collection of [Claude Skills](https://www.anthropic.com/claude) for writing pull requests and issues that a busy reader can act on. The skills are written in Japanese and produce Japanese text.

忙しくて文脈を共有していない読み手が、冒頭で要点をつかみ、本文で判断の理由を追える PR と issue を書くための [Claude Skills](https://www.anthropic.com/claude) のコレクションです。skill は日本語で書かれていて、日本語の本文を書きます。

---

## Skills

### writing-pr

**EN**: Writes a pull request title and body. The opening states why the change is needed, what was done, and what is gained. The body records the decisions made, the trade-offs, and what was not verified. Every claim in the body is checked against something that was actually verified.

**JA**: PR のタイトルと本文を書きます。冒頭に「したいこと → この PR でやったこと → 得られること」を書き、本文に、決めたこと・引き換え・確かめていないことを残します。本文で言い切ったことに、確かめが対応しているかを突き合わせます。

**Trigger examples (JA)**: `PR書いて`, `PR出して`, `PRの説明を直して`, `本文を差分に合わせて`

---

### writing-issue

**EN**: Writes an issue. It investigates the current code first, turns what has to be decided into answerable questions, and leaves the decisions to people. An issue can stop at any stage: filed only, partly decided, ready to implement, or closed without doing it. The opening always says how far things are decided.

**JA**: issue を書きます。先に今のコードを調べ、決めることを答えられる問いにして人に返し、結論は埋めません。起票だけして止まる、一部だけ決まる、全部決まって実装に進む、やらないと決めて閉じる、のどこで止まっても、冒頭を読めば今どこまで決まっているかが分かる形にします。

**Trigger examples (JA)**: `issue書いて`, `これissueにしておいて`, `検討issue`, `決めることまとめて`

---

## What the skills aim for / ねらい

- **冒頭だけ読めば分かる。** なぜ要るか、何をしたか、何が得られるか、どこを見ればよいか
- **分かっていることは言い切り、分かっていないことは言い切らない。** 確かめていないことを、確かめたように書かない
- **決めるのは人。** 決まっていないことを Claude が埋めない。問いにして返す
- **書くことが無い見出しは立てない。** 同じことを 2 回書かない

`references/examples.md` に、架空の変更で書いた本文の例があります。

---

## How to Use / 使い方

### Quick install with npx

Install both skills:

```bash
npx skills add miyakoshi-3854/writing-skills/skills
```

Or install one by name:

```bash
npx skills add miyakoshi-3854/writing-skills/skills --skill <skill-name>
```

### Manual install (Claude Code)

Copy the skill folder, including `references/`, into your skills directory.

skill のフォルダを、`references/` ごと skills の置き場に写します。

```bash
git clone https://github.com/miyakoshi-3854/writing-skills.git
cp -R writing-skills/skills/writing-pr writing-skills/skills/writing-issue ~/.claude/skills/
```

To share them with a team, put them in the repository's `.claude/skills/` instead.

チームで使うときは、リポジトリの `.claude/skills/` に置きます。

### Repository conventions / リポジトリごとの決まり

The skills contain no project-specific rules. They follow the conventions they find in the repository (`CLAUDE.md`, `CONTRIBUTING.md`, PR and issue templates, recent PRs and issues). Write your own rules there, for example title prefixes or who decides open questions.

skill には、特定のプロジェクトの決まりは入っていません。リポジトリにある決まり（`CLAUDE.md`、`CONTRIBUTING.md`、PR や issue のテンプレート、最近の PR と issue）に合わせて書きます。タイトルの頭に付けるものや、決まっていないことを誰に持ち上げるかは、そこに書いてください。

---

## Structure / 構成

```
writing-skills/
└── skills/
    ├── writing-issue/
    │   ├── SKILL.md
    │   └── references/
    │       └── examples.md
    └── writing-pr/
        ├── SKILL.md
        └── references/
            └── examples.md
```

---

## License

MIT
