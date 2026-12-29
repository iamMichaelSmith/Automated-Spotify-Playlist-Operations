# Verification Checklist

## Tests

```bash
python3 -m unittest discover -s tests -q
```

## Review path

1. Read `README.md` for the workflow overview and architecture diagram.
2. Open `docs/DEMO.md` for the submission/verification journey.
3. Review `src/playlist_manager.py` for the CLI workflow.
4. Review `tests/test_playlist_manager.py` for core behavior checks.
5. Open sample inputs:
   - `samples/discord_form_message.txt`
   - `samples/webhook_payload.json`

## Proof artifacts

- `docs/images/step-02-save-playlist-page.jpg`
- `docs/images/step-03-email-reply-screenshot-proof.jpg`
- Matching copies also under `docs/screenshots/` for older doc links

## Ops coverage

- Submission, approval, and cleanup commands are documented in the README and `docs/OPERATIONS.md`
- State files are written under `state/` (gitignored)
