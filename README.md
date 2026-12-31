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
- **Public and private posts**, synced through the repository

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
| `login` / `logout` | Owner access |
| `forget` | Remove the saved token from this browser |

## Built with

Plain HTML, CSS and JavaScript. No frameworks and no build step. Fonts are loaded from Google Fonts.

## Run it locally

```bash
git clone https://github.com/aayushbannapure/devthoughts.git
cd devthoughts
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Storage and security

Posts live in `posts.json` in this repository, read and written through the GitHub API. There is no separate server.

- **Public posts** are plain text and visible to everyone.
- **Private posts** have their title and text encrypted in the browser (AES-GCM, key derived with PBKDF2). Their dates and approximate sizes remain visible in the file.
- The owner’s GitHub token is stored in the browser only in encrypted form.
- Posts sync across devices and survive clearing site data.
- A forgotten passphrase means private posts cannot be recovered.
- Git history keeps old versions, so anything published as public stays there.

## Browser notes

The command bar’s refraction effect is aimed at Chromium-based browsers. Other browsers are meant to fall back to frosted glass.
