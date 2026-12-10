# Developer site for AdMob app-ads.txt and App Store privacy policy

Upload the **contents of this folder** to the repository **`hsye220.github.io`** (the GitHub user site), at the repository root.

## Steps

1. Create a public repository named exactly `hsye220.github.io` under the `hsye220` account.
2. Upload everything in this folder to the repository root, keeping the `freecell-ios/` subfolder.
3. Settings → Pages → Source: Deploy from a branch → Branch: `main` / root. Save.
4. Wait for the Pages deployment, then verify:
   - `https://hsye220.github.io/app-ads.txt` returns the plain text line
   - `https://hsye220.github.io/privacy.html` returns the privacy page
   - `https://hsye220.github.io/freecell-ios/privacy.html` returns the privacy page (this is the URL currently used in App Store Connect)
5. In AdMob → app-ads.txt → click “检查是否更新”.
6. After the current App Review finishes (metadata is locked now), change the App Store Marketing URL for all three locales to `https://hsye220.github.io/` (or `https://hsye220.github.io/freecell-ios/`), then re-check in AdMob.

## Notes

- `app-ads.txt` must be at the **domain root**: `https://hsye220.github.io/app-ads.txt`.
- The `freecell-ios/` subfolder exists so the existing App Store privacy URL keeps working.
- If the `freecell-ios` project repository also has GitHub Pages enabled, its Pages site takes precedence for `/freecell-ios/`; in that case copy `privacy.html` into that repository instead.
