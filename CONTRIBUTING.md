# Contributing / Como contribuir

1. Open an issue before large changes. / Abra uma issue antes de mudanças grandes.
2. `pip install -r requirements.txt`, then `pytest tests/` — all tests must pass (CI blocks on failures).
3. Format and lint: `black src tests` and `ruff check src tests`.
4. Write the failing test first, then the fix. Security and liveness changes need a regression test.
5. Never commit real face images, embeddings, API keys or `.env`. Biometric data is personal data (LGPD/GDPR).

By contributing you agree your work is released under the MIT License.
