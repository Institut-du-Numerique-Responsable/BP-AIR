# Image de partage du site

`og-bp-air.html` produit `docs/assets/img/og-bp-air.png` (1200 × 630), l'image affichée quand un lien vers le site ou le dépôt est partagé.

Régénérer l'image depuis la racine du dépôt (macOS, Chrome et police Avenir Next) :

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
  --hide-scrollbars --force-device-scale-factor=1 --window-size=1200,630 \
  --screenshot="$PWD/docs/assets/img/og-bp-air.png" \
  "file://$PWD/outils/image-partage/og-bp-air.html"
oxipng -o 4 --strip safe docs/assets/img/og-bp-air.png
```

Mettre à jour les nombres de fiches par thème quand une fiche s'ajoute ou disparaît.
