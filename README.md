# Rate Photos

A Codex skill for reviewing still photos in Apple Photos on your Mac. Pick photos for a specific purpose or rate an album in three passes.

A blurry photo of your child's first steps may be worth keeping even if you wouldn't print it. That's why the skill treats star ratings and shortlists separately.

## Install

You'll need Git and Codex with Computer Use access to Apple Photos on macOS. To change ratings, Codex must be able to read and set stars in Photos.

### Install with npx (recommended)

With Node.js and npm installed, run this in Terminal.

```sh
npx skills add liewcf/rate-photos
```

Make sure **Codex** is selected. Choose **Global** to use the skill across projects or **Project** to install it in the current directory only. Keep **Symlink** selected and confirm the installation.

### Manual installation with Git

If you prefer to skip npm, clone the skill directly into your personal skills folder.

```sh
git clone https://github.com/liewcf/rate-photos.git ~/.agents/skills/rate-photos
```

## Try a shortlist first

Start a new Codex chat and type `$rate-photos`. If the skill doesn't appear, restart Codex.

Replace `My Trip` with the exact name of your album. If two albums share a name, include the folder path.

```text
$rate-photos "My Trip" shortlist 12 photos for a family photo book. Include at least one photo from each day.
```

This leaves Photos unchanged. Tell Codex about people or moments you don't want it to miss.

## Rate an album

**A standard pass can change star ratings as it runs.** Ask for one pass at a time. Wait for it to finish before starting the next one.

| Prompt | What happens |
| --- | --- |
| `$rate-photos "My Trip" pass 1` | Review unrated stills. Give 1★ to reject candidates, 2★ to weak or redundant shots and 3★ to keepers. |
| `$rate-photos "My Trip" pass 2` | Revisit the keepers from pass 1 and promote standouts to 4★. |
| `$rate-photos "My Trip" pass 3` | Compare all the standouts from pass 2 before giving any highlights 5★. |

Passes 1 and 2 pause after about 20 photos for your feedback. Say `continue` to resume the same pass. Later passes use the previous pass's verified list. Existing stars alone don't qualify a photo.

### Want to review existing ratings too?

```text
$rate-photos "My Trip" pass 1 --fresh
```

Repeat `--fresh` for passes 2 and 3. A fresh review includes previously rated photos and saves proposals only. After all three passes, compare the proposed ratings with the originals and approve the changes you want.

## Privacy and limits

- Codex needs to see the photos on your screen. Check your Codex data settings before reviewing private albums.
- Review logs can contain filenames, capture times, subject descriptions and ratings. By default, they stay on your Mac under `~/Library/Application Support/Codex/rate-photos/`.
- The skill skips videos and leaves Favorites, edits and album order alone. A 1★ rating never deletes a photo.

See the [skill instructions](SKILL.md) and [photography criteria](references/photography-criteria.md) for details.

## License

[MIT](LICENSE) © 2026 Cheon Fong Liew
