# Deck the tree

A small web app for decorating a Christmas tree. Design your own ornaments, hang them on the branches, choose the tree's shape and colour, add a topper, tinsel and lights, then save the tree and share it with a link.

Everything is in one file, `index.html`. It has no build step and no server, and it doesn't need an account.

## What it does

- **Ornament workshop:** six shapes, colours, patterns, finishes, caps, initials and sizes.
- **Tree:** five shapes (classic, slim, bushy, four tiers, cone), seven colours, soft or spiky branch tips, and optional snow.
- **Trimmings:** five toppers, tinsel in three styles, and lights with colour sets (or your own colours), amounts, effects, speed, bulb size and glow.
- **Gallery:** trees you save are kept in your own browser. "Copy link" packs a tree into a link you can send to anyone. Opening the link shows the tree, ready to copy and decorate.

## Publishing on GitHub Pages

1. Create a new **public** repository on GitHub.
2. Choose **Add file → Upload files**, drag in `index.html` and `README.md`, and commit.
3. Go to **Settings → Pages**. Under "Build and deployment", set the source to **Deploy from a branch**, choose `main` and `/ (root)`, and save.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Notes

- Saved trees and your current tree live in each visitor's browser (localStorage). Nothing is sent to a server.
- Share links hold the whole tree in the part of the address after `#`, so they work without any backend.
- Fonts are loaded from Google Fonts. If those are blocked, the page falls back to system fonts.

## CPL Christmas Arcade

Created by [Alice C Helliwell](https://www.alicehelliwell.com/). Hosted at <https://cpl-arcade.github.io/arcade/games/deck-the-tree/>. The original game JavaScript is unchanged. The CPL version adds attribution, a return link and canonical page metadata. The cabinet preview is rendered from the game’s original tree and ornament SVG functions.
