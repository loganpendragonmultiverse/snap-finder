# Snap Finder development

Source authority: this repository. Serve public/ only. Use synthetic test data. Never commit .env or runtime data. Keep versions, changelog, installers and tests consistent. Gold means the owner released this scope as-is; it is not a future support promise. Use a branch and CI for subsequent releases.

## Release checks for 1.1.4

For 1.1.4 use a clean source tree and synthetic SQLite data. Run php install.php, php artisan test, composer audit and npm audit. Build the release with python tools/package.py and verify the packaged VERSION, public/build/manifest.json and SHA256SUMS.txt before publication.
