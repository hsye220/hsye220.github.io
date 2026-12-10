# Developer site

Upload the contents of this folder to the **`hsye220.github.io`** repository root.

## Structure

- `/app-ads.txt` — **must stay at the domain root** for AdMob
- `/index.html` — small developer landing page
- `/freecell-ios/` — everything FreeCell specific:
  - `index.html` — app page
  - `privacy.html` — privacy policy
  - `app-ads.txt` — copy only; AdMob reads the root one
  - `icon.png`
  - `screenshots/`

## Final URLs

```text
App page:     https://hsye220.github.io/freecell-ios/
Privacy:      https://hsye220.github.io/freecell-ios/privacy.html
app-ads.txt:  https://hsye220.github.io/app-ads.txt   (root, required)
```

## App Store Connect (1.0.1)

```text
Marketing URL: https://hsye220.github.io/freecell-ios/
Support URL:   https://hsye220.github.io/freecell-ios/
Privacy URL:   https://hsye220.github.io/freecell-ios/privacy.html
```

## AdMob

The app-ads.txt crawler uses the app's store-listing **domain**. The Marketing URL
`https://hsye220.github.io/freecell-ios/` still resolves to domain `hsye220.github.io`,
so `https://hsye220.github.io/app-ads.txt` is what AdMob reads. The copy inside
`/freecell-ios/` is only for humans.
