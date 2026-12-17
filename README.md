# Input Controller – בקר צף לשליטה בסמן ובלוח

ריפו שמכיל את פרויקט האנדרואיד **Input Controller** בקובץ ארכיון (`app.zip`) יחד עם workflows שחולצים ובונים אותו.

## מה זה עושה

- **`FloatingControllerService`** – שירות שמציג פאנל צף (`floating_panel.xml`) מעל כל האפליקציות עם כפתורים:
  - ◀ / ▶ – הזזת הסמן שמאלה/ימינה
  - 📋 – הדבקת תוכן הלוח לשדה הקלט שנמצא בפוקוס
  - ידית גרירה – הזזת הפאנל
  - ✕ – סגירת הפאנל
- **`CursorAccessibilityService`** – שירות נגישות המאפשר להזיז את הסמן ולבצע פעולות הקלדה/הדבקה באפליקציות אחרות.
- **`OverlayManager`** ו-`SettingsManager` – ניהול חלון הצף וההעדפות.
- הרשאות נדרשות: `SYSTEM_ALERT_WINDOW` (הצגה מעל אפליקציות) והפעלת שירות הנגישות.

## מה יש בריפו

| קובץ | תיאור |
|---|---|
| `app.zip` | פרויקט האנדרואיד המלא (`inputcontroler`) – קוד ג'אווה, פריסות, מחרוזות ואייקון. חולץ בעזרת `extract.yml`/`main.yml` |
| `.github/workflows/extract.yml`, `main.yml` | חילוץ `app.zip` ובנייה |
| `.github/workflows/test.yml` | Workflow בדיקה (הדפסת טקסט) |

## דרישות

`minSdk 16`, `targetSdk 35`, פרויקט Gradle / Android Studio.

## בנייה

חלצו את `app.zip`, פתחו את הפרויקט ב-Android Studio ובנו APK, או הריצו את ה-workflow.
