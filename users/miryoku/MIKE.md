```
qmk compile -c -kb crkbd/rev1 -km manna-harbour_miryoku \
  -e MIRYOKU_ALPHAS=COLEMAKDH \
  -e MIRYOKU_EXTRA=COLEMAKDH \
  -e MIRYOKU_TAP=COLEMAKDH \
  -e MIRYOKU_NAV=VI \
  -e MIRYOKU_CLIPBOARD=MAC \
  -e MIRYOKU_LAYERS=FLIP # build for crkbd with alternative layouts
```

```
qmk flash -c -kb crkbd/rev1 -km miryoku \
  -e MIRYOKU_ALPHAS=COLEMAKDH \
  -e MIRYOKU_EXTRA=COLEMAKDH \
  -e MIRYOKU_TAP=COLEMAKDH \
  -e MIRYOKU_NAV=VI \
  -e MIRYOKU_CLIPBOARD=MAC
```
