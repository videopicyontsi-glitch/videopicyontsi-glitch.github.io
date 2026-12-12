# Liquid tek

חנות אונליין ל-Liquid tek – טבליות מבעבעות: AeroSpark, HydroCore, ChronoGlow, OmniVital ו-SilkDrop.

אתר סטטי (HTML/CSS/JS בקובץ אחד) – עובד ב-GitHub Pages, Netlify, Vercel או Railway בלי בנייה.

## הגדרות
בתחילת הסקריפט ב-`index.html` יש אובייקט `CONFIG`:
- `payLink` – קישור לעמוד התשלום בכרטיס אשראי מחברת הסליקה (Grow / Cardcom / PayPlus / Tranzila / Stripe). `{amount}` מוחלף בסכום ההזמנה, `{items}` בתיאור הפריטים.
- `freeShip`, `shipFee` – סף משלוח חינם ודמי משלוח.
- `instagram`, `tiktok` – קישורים לרשתות.

מוצרים, מחירים וחבילות – במערכים `PRODUCTS` ו-`PACKS`.

## הפעלה מקומית
פותחים את `index.html` בדפדפן.
