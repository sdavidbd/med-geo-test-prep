# חזרה למבדק: הים התיכון

אפליקציית חזרה בעברית למבדק בגיאוגרפיה (מבוא ופרק 1 "הים"): שאלות אמריקאיות לפי נושא, מבדק מלא, מושגים, מדינות חופי הים התיכון וערי הבירה, ומפה ריקה למילוי.

- קובץ אחד: `index.html`. אין שלב בנייה ואין שרת.
- ההתקדמות נשמרת בדפדפן של כל משתמש (localStorage), ולכן אין צורך במסד נתונים.
- גבולות המדינות במפה: [world-atlas](https://github.com/topojson/world-atlas) (Natural Earth, נחלת הכלל).

## אירוח ב־Cloudflare Pages
1. Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git.
2. בוחרים את המאגר הזה.
3. Framework preset: None. Build command: ריק. Build output directory: `/`.
4. Save and Deploy. כל push ל־main יעדכן את האתר אוטומטית.
