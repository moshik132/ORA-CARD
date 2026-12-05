# ORA 3D Card

כרטיס Lovelace לרכבי GWM ORA, מבוסס על האינטגרציה https://github.com/moryoav/ha-gwm-ev

## התקנה דרך HACS
1. HACS ← מאגרים מותאמים אישית ← הוסף את כתובת הריפו, קטגוריה Dashboard.
2. הורד את `ORA 3D Card` ובצע רענון קשיח לדפדפן.

## התקנה ידנית
1. העתק את `ora-3d-card.js` אל `/config/www/ora-card/ora-3d-card.js`.
2. הוסף משאב: `/local/ora-card/ora-3d-card.js`, סוג `module`.

## YAML

```yaml
type: custom:ora-3d-card
title: ORA 5
entity_prefix: gwm_ora_5_suv
language: he
color: grey         # צבע הרכב במבט מלמעלה: green, white, black, grey, blue, beige, pink, red
image_url: ""       # ריק = תמונת ORA 5 המובנית בקובץ
tire_pressure_unit: psi
require_unlock_pin: false
custom_entities: []
```

פקודות (נעילה, מזגן, חלונות) זמינות רק לאחר הפעלת פקודות מרחוק באינטגרציית GWM.
