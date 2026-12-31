# /dev/thoughts

> A blog that thinks it’s an operating system.

**[Live demo](https://aayushbannapure.github.io/dev-thoughts/)**

`/dev/thoughts` is a single-file blog with a systems programming flavour. Posts are files, the home page is `ls -l`, and there’s a command line at the bottom.

## Features

- **Shell interface:** read, edit and shuffle posts by typing commands, or just click
- **Hex viewer:** inspect the first 512 bytes of any post with `xxd`
- **Memory map:** every post is a block, sized by its length in bytes
- **Vim-flavoured editor:** `Ctrl/⌘ + S` to write, `Esc` to quit
- **Synthesized sound:** typewriter clacks and terminal blips via the Web Audio API, with a mute button
- **Visuals:** liquid glass panels over an anti-design background, with a cursor underglow
- **Backups:** export and restore your posts as JSON

## Commands

`N` is the post number shown in the file list.

| Command | Action |
|---|---|
| `help` | List the commands |
| `ls` | List all posts |
| `cat N` | Read a post |
| `xxd N` | View a post as a hex dump |
| `vim N` | Edit a post |
| `touch` | Create a new post |
| `shuf` | Open a random post |

## Built with

Plain HTML, CSS and JavaScript. No frameworks and no build step. Fonts are loaded from Google Fonts.

## Run it locally

```bash
git clone https://github.com/aayushbannapure/devthoughts.git
cd devthoughts
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Where posts are stored

Posts are saved in your browser’s `localStorage`. There is no server or database.

- Visitors see only the posts saved in their own browser.
- Posts don’t sync between devices or web addresses.
- Clearing site data deletes them, so keep a backup.
- Storage isn’t encrypted, so don’t keep secrets in it.

## Browser notes

The command bar’s refraction effect is aimed at Chromium-based browsers. Other browsers are meant to fall back to frosted glass.
