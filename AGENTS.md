# Profile maintenance

Preserve unrelated product tiles and links. Render selected tiles with scripts/build-bento.mjs; approved icon sources live in docs/icons. Use tile-handlefree to regenerate only Handlefree (formerly Teslatch; never reintroduce that name). Its full-width row is the first row of the bento (owner request, 9 October 2026) and links to https://handlefree.app/.

Handlefree is on the App Store since 7 October 2026: its tile shows a red "New release" badge and Apple's official "Download on the App Store" badge, no beta label, and the tagline "Skip the handle of your Tesla. A simpler way in." Tesla is named only descriptively; the README alt text carries the non-affiliation note. Handlefree is an iPhone app: no Web chip on its tile (the site is not a web app). App source is private. Check node --check, generated image appearance, Markdown links and git diff --check before publishing.

DoubleSpace has a wide tile linking to its GitHub guide. Render with node scripts/build-bento.mjs . tile-doublespace tile-doublespace-mobile and check both hero themes. Preserve the existing tile order.
