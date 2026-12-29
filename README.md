# Automated Spotify Playlist Operations

Python automation that turns playlist submissions into approved Spotify adds — with verification gates and automatic 30-day cleanup.

## The problem

Music ops teams often handle playlist submissions by hand: copy a link, check the artist, add the track, remember to remove it later. That process drops leads, clumps new songs together, and leaves stale tracks on the playlist. This project automates the queue, approval, insertion, and lifecycle cleanup while keeping a human verification step before anything hits Spotify.

## Key features

- Ingest submissions from Squarespace forms (via Zapier) and/or a Discord form feed
- Verification email gate with screenshot confirmation before approval
- Spotify OAuth token refresh and playlist add/remove via the Web API
- Staggered insert positions so new tracks do not clump at the top
- Automatic removal after 30 days
- Local CSV/JSON state for submissions and active playlist entries

## Tech stack

- **Language:** Python 3 (stdlib only — `argparse`, `csv`, `json`, `urllib`)
- **APIs:** Spotify Web API (OAuth refresh + playlist tracks)
- **Integrations:** Squarespace forms, Zapier routing, Discord form channel, email verification
- **Storage:** CSV submission log + JSON active-entry store under `state/`
- **CI:** GitHub Actions running `python -m unittest`

## Architecture

```mermaid
flowchart TD
  A[Squarespace form] --> B[Zapier]
  B --> C[Discord #website-forms]
  C --> D[Playlist Manager CLI]
  D --> E[Verification email]
  E --> F[Screenshot reply]
  F --> G[Approve + Spotify add track]
  G --> H[Active entries state]
  H --> I[Daily cleanup cron]
  I --> J[Spotify remove track]
```

Demo submission page used by this workflow: [blakmarigold.com/playlist-submission](https://www.blakmarigold.com/playlist-submission)

More detail: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) · [`docs/DEMO.md`](docs/DEMO.md) · [`docs/OPERATIONS.md`](docs/OPERATIONS.md)

## Screenshots

Submitter saves the playlist (verification step):

![Submitter saves playlist](docs/images/step-02-save-playlist-page.jpg)

Submitter replies with screenshot proof before auto-add:

![Email reply screenshot proof](docs/images/step-03-email-reply-screenshot-proof.jpg)

## Quick start

### 1. Clone

```bash
git clone https://github.com/iamMichaelSmith/Automated-Spotify-Playlist-Operations.git
cd Automated-Spotify-Playlist-Operations
```

### 2. Configure environment

Copy `.env.example` and set:

| Variable | Purpose |
| --- | --- |
| `SPOTIFY_CLIENT_ID` | Spotify app client ID |
| `SPOTIFY_CLIENT_SECRET` | Spotify app client secret |
| `SPOTIFY_REFRESH_TOKEN` | OAuth refresh token |
| `PLAYLIST_ID` | Optional default playlist ID |
| `PLAYLIST_OPS_STATE_DIR` | Optional state directory (default: `state`) |

Load those into your shell (or a `.env` loader). Never commit live secrets.

### 3. Submit a test lead

```bash
python3 src/playlist_manager.py submit \
  --name "Test Artist" \
  --email "artist@example.com" \
  --track-url "https://open.spotify.com/track/0qGusnDxYospgRJ9w7UUkz" \
  --playlist-url "https://open.spotify.com/playlist/0HlSskyngVugWJd10JbgKW"
```

### 4. Approve and add

```bash
python3 src/playlist_manager.py approve --email "artist@example.com"
```

### 5. Run cleanup

```bash
python3 src/playlist_manager.py cleanup
```

## Usage

| Command | What it does |
| --- | --- |
| `submit` | Queue a submission after validating the Spotify track URL |
| `approve` | Find the pending row by email, add the track at a staggered position, schedule removal |
| `cleanup` | Remove active entries whose 30-day window has expired |

### Insertion strategy

Approved songs are staggered so the playlist still feels curated:

- 1st add: position 18
- 2nd add: position 22
- 3rd add: position 26
- 4th add: position 29
- then +3 for each next add (32, 35, 38, …)

Sample inputs live in [`samples/`](samples/).

## Tests

```bash
python3 -m unittest discover -s tests -q
```

CI runs the same command on Python 3.11 (see [`.github/workflows/ci.yml`](.github/workflows/ci.yml)).

## Repository layout

```text
.
├─ docs/                 # architecture, demo, operations, images
├─ samples/              # example Discord message + webhook payload
├─ src/playlist_manager.py
├─ tests/
├─ .env.example
├─ LICENSE
└─ README.md
```

## Security

- Keep OAuth credentials in env vars or a secret manager
- Rotate immediately if a token is exposed
- Runtime state under `state/` is gitignored

## What I built / learned

- Wired a real creator-economy intake path (form → Zapier → Discord → CLI) instead of a toy API wrapper
- Kept a human verification gate before mutating a live Spotify playlist
- Handled OAuth refresh and playlist mutations with plain Python and the Spotify Web API
- Modeled submission lifecycle state (queue → approved → timed removal) with simple local files
- Documented ops commands so another person can run submit, approve, and cleanup without reverse-engineering the script
