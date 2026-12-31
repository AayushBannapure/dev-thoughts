# /dev/thoughts

> A blog that thinks it’s an operating system.

**[Live demo](https://aayushbannapure.github.io/dev-thoughts/)**

`/dev/thoughts` is a single-file blog with a systems programming flavour. Posts are files, the home page is `ls -l`, and there’s a command line at the bottom.

## Features

- A terminal-only interface with command history and tab completion
- A small Vim-style editor (`:w`, `:wq`, `:q`, `:q!`)
- Public and private (encrypted) posts, synced through `posts.json`
- Typing sounds, a boot sequence and an anti-design backdrop

## Commands

Run `help` for the full list. Start with `ls -l`, then `cat FILE`.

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
