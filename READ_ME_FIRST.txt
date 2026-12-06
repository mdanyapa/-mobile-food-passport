# Mobile Food Passport - two-file GitHub upload

This shortcut is for iPhone users. Your source code is compressed inside Dockerfile.
Upload **both** files, `Dockerfile` and `render.yaml`, to the TOP LEVEL of your GitHub repository `mdanyapa/mobile-food-passport`.
Do not upload the ZIP file as-is.

1. Open https://github.com/mdanyapa/mobile-food-passport and choose Add file > Upload files.
2. Select Dockerfile and render.yaml from the two-file folder in the Files app.
3. Choose Commit changes (main branch). Verify both filenames are visible at the root of the repository.
4. Render then reads render.yaml. A paid Render Starter service with persistent 1GB disk is specified; review costs before approving any deployment.

This is a pilot application with security review and third-party integrations still outstanding. Use test records, not real sensitive customer documents, until production security checks are complete.
