# Codex project instructions

- Preserve original media in `videos/raw/`; never modify or delete it.
- Put intermediate selections in `videos/selected/` and drafts in `output/drafts/`.
- Put approved final exports in `output/final/`.
- Keep reusable automation in `scripts/` and configuration in `config/`.
- Do not commit secrets, credentials, private media, or generated video files.
- Follow these long-term development principles:
  1. Keep each Agent and module focused on one responsibility.
  2. Use the fixed input and output paths defined in `docs/io-specification.md`.
  3. Never modify, move, rename, delete, or overwrite original media in `videos/raw/`.
  4. Record important project changes through intentional Git commits after user review.
  5. Stabilize and verify the current workflow before adding new features or platforms.
- Before changing the V1 workflow, update `docs/workflow-v1.md` when appropriate.
