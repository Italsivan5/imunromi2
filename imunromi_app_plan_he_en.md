# ImunRomi — Mobile Fitness & Healthy Lifestyle App Plan

> **Language support:** The app must support **English and Hebrew** with a visible language switch option.  
> **תמיכה בשפות:** האפליקציה חייבת לתמוך ב־**עברית ואנגלית** עם אפשרות ברורה להחלפת שפה.

---

## 1. App Concept / קונספט האפליקציה

**ImunRomi** is a real mobile-first fitness and healthy lifestyle app designed to feel like:

- A personal coach
- A supportive friend
- A gentle habit tracker
- A fun motivation system

**ImunRomi** היא אפליקציית מובייל אמיתית לאורח חיים בריא וכושר, שמרגישה כמו:

- מאמנת אישית
- חברה תומכת
- עוזרת לבניית הרגלים
- מערכת מוטיבציה נעימה ומהנה

The app should help a teenage girl improve:

- Fitness habits
- Water drinking
- Balanced meals
- Sleep routine
- Self-care consistency

האפליקציה תעזור לשפר:

- הרגלי כושר
- שתיית מים
- ארוחות מאוזנות
- שגרת שינה
- זמן אישי וטיפוח עצמי

> Important: The app should encourage healthy habits only. It should not focus on weight loss, calories, body comparison, or negative body language.

> חשוב: האפליקציה תעודד הרגלים בריאים בלבד. אין להתמקד בירידה במשקל, קלוריות, השוואות גוף או שפה שלילית כלפי הגוף.

---

## 2. Language Requirement / דרישת שפה

The app must support two languages:

- English
- Hebrew

האפליקציה חייבת לתמוך בשתי שפות:

- אנגלית
- עברית

### Language Switch / החלפת שפה

Add a language toggle button in the app header or profile/settings area:

```text
EN | HE
```

או:

```text
English | עברית
```

### Behavior / התנהגות

- Default language can be English.
- User can switch to Hebrew at any time.
- Selected language should be saved in `localStorage`.
- On future openings, load the saved language automatically.
- Hebrew layout should support RTL direction.
- English layout should support LTR direction.

- שפת ברירת המחדל יכולה להיות אנגלית.
- המשתמשת יכולה לעבור לעברית בכל רגע.
- השפה שנבחרה תישמר ב־`localStorage`.
- בפתיחות עתידיות האפליקציה תיטען בשפה שנבחרה.
- בעברית יש להשתמש בכיוון RTL.
- באנגלית יש להשתמש בכיוון LTR.

### Required Technical Logic / לוגיקה טכנית נדרשת

```js
function setLanguage(lang) {
  data.language = lang;
  document.documentElement.lang = lang;
  document.documentElement.dir = lang === 'he' ? 'rtl' : 'ltr';
  saveData();
  renderApp();
}
```

---

## 3. First-Time Opening Flow / פתיחה ראשונה

On the first time opening the app only, the user creates a profile.

בפתיחה הראשונה בלבד, המשתמשת יוצרת פרופיל.

### Setup Screen Fields / שדות במסך ההקמה

- Choose a username
- Upload a profile picture or choose an avatar
- Choose language: English / Hebrew
- Click **Start My Journey**

- בחירת שם משתמש
- העלאת תמונת פרופיל או בחירת אווטאר
- בחירת שפה: עברית / אנגלית
- לחיצה על **Start My Journey / להתחיל את הדרך שלי**

### Future Openings / פתיחות עתידיות

- If profile exists in `localStorage`, skip setup.
- Go directly to the Home screen.
- Load selected language automatically.

- אם קיים פרופיל ב־`localStorage`, מדלגים על מסך ההקמה.
- עוברים ישירות למסך הבית.
- השפה שנבחרה נטענת אוטומטית.

---

## 4. Main Screens / מסכים עיקריים

The app should be a single HTML file working as a single-page app.

האפליקציה תהיה קובץ HTML אחד שעובד כאפליקציית עמוד יחיד.

### Screens / מסכים

1. Setup Screen / מסך הקמת פרופיל
2. Home Screen / מסך בית
3. Workout Screen / מסך אימון
4. Nutrition Screen / מסך תזונה
5. Water Tracker Screen / מסך מעקב מים
6. Daily Tasks Screen / מסך משימות יומיות
7. Achievements Screen / מסך הישגים
8. Profile / Reset Screen / מסך פרופיל ואיפוס

Only one screen should be visible at a time.

רק מסך אחד יוצג בכל פעם.

---

## 5. Home Page / מסך הבית

At the top, show:

- User name
- Profile picture or avatar
- Streak days, starts at 0
- Points, starts at 0
- Achievements, empty at the beginning
- Language switch button

בחלק העליון יש להציג:

- שם משתמשת
- תמונת פרופיל או אווטאר
- רצף ימים, מתחיל מ־0
- נקודות, מתחילות מ־0
- הישגים, ריקים בהתחלה
- כפתור החלפת שפה

### English Example

```text
Hi, Romi 🌸
Small steps count. Choose one healthy action today.

🔥 Streak: 0 days
⭐ Points: 0
🏆 Achievements: 0 unlocked
```

### Hebrew Example

```text
היי, רומי 🌸
גם צעדים קטנים נחשבים. בחרי פעולה בריאה אחת להיום.

🔥 רצף: 0 ימים
⭐ נקודות: 0
🏆 הישגים: 0 נפתחו
```

---

## 6. No Fake Progress Rule / כלל ללא התקדמות מזויפת

Everything must start from zero.

הכול חייב להתחיל מאפס.

Initial values:

```text
Streak: 0
Points: 0
Achievements: locked / empty
Workout completed: false
Meals completed: 0
Water cups: 0
Tasks completed: 0
```

Progress should only increase after the user actually completes actions.

ההתקדמות תעלה רק אחרי שהמשתמשת מבצעת פעולה אמיתית.

---

## 7. Navigation / ניווט

Use a mobile-style bottom navigation.

יש להשתמש בניווט תחתון בסגנון מובייל.

### English Labels

```text
Home | Workout | Meals | Water | Tasks | Awards
```

### Hebrew Labels

```text
בית | אימון | ארוחות | מים | משימות | הישגים
```

Recommended icons:

- Home / בית: 🏠
- Workout / אימון: 💪
- Nutrition / ארוחות: 🥗
- Water / מים: 💧
- Tasks / משימות: ✅
- Achievements / הישגים: 🏆

---

## 8. Data Storage Plan / תכנון שמירת נתונים

Use browser `localStorage`.

יש להשתמש ב־`localStorage` של הדפדפן.

### Main Data Object / אובייקט נתונים ראשי

```js
const defaultData = {
  profileCreated: false,
  username: '',
  avatar: '',
  profileImage: '',
  language: 'en',
  points: 0,
  streak: 0,
  lastActiveDate: '',
  lastSuccessfulDate: '',
  completedToday: {
    workout: false,
    breakfast: false,
    lunch: false,
    snack: false,
    dinner: false,
    waterCups: 0,
    waterGoalRewarded: false,
    sleep: false,
    selfCare: false
  },
  awardedToday: {
    workout: false,
    breakfast: false,
    lunch: false,
    snack: false,
    dinner: false,
    allMeals: false,
    waterGoal: false,
    sleep: false,
    selfCare: false,
    allTasks: false
  },
  achievements: {
    newStarter: false,
    sevenDayStreak: false,
    hundredPoints: false,
    thirtyDaysConsistency: false
  }
};
```

---

## 9. Translation Dictionary / מילון תרגום

Use a translation object for all UI text.

יש להשתמש באובייקט תרגום לכל הטקסטים בממשק.

```js
const translations = {
  en: {
    appName: 'ImunRomi',
    startJourney: 'Start My Journey',
    usernamePlaceholder: 'Choose your username',
    home: 'Home',
    workout: 'Workout',
    meals: 'Meals',
    water: 'Water',
    tasks: 'Tasks',
    awards: 'Awards',
    streak: 'Streak',
    points: 'Points',
    achievements: 'Achievements',
    completeWorkout: 'Complete workout',
    addCup: '+ Add cup',
    breakfast: 'Breakfast',
    lunch: 'Lunch',
    snack: 'Healthy snack',
    dinner: 'Dinner',
    sleepWell: 'Sleep well',
    selfCare: 'Personal self-care time',
    locked: 'Locked',
    unlocked: 'Unlocked',
    progressMessage: 'Small steps count. Choose one healthy action today.'
  },
  he: {
    appName: 'ImunRomi',
    startJourney: 'להתחיל את הדרך שלי',
    usernamePlaceholder: 'בחרי שם משתמש',
    home: 'בית',
    workout: 'אימון',
    meals: 'ארוחות',
    water: 'מים',
    tasks: 'משימות',
    awards: 'הישגים',
    streak: 'רצף',
    points: 'נקודות',
    achievements: 'הישגים',
    completeWorkout: 'סיימתי אימון',
    addCup: '+ הוספת כוס',
    breakfast: 'ארוחת בוקר',
    lunch: 'ארוחת צהריים',
    snack: 'נשנוש בריא',
    dinner: 'ארוחת ערב',
    sleepWell: 'שינה טובה',
    selfCare: 'זמן אישי לעצמי',
    locked: 'נעול',
    unlocked: 'נפתח',
    progressMessage: 'גם צעדים קטנים נחשבים. בחרי פעולה בריאה אחת להיום.'
  }
};
```

---

## 10. Points System / מערכת נקודות

Points start from 0 and are awarded only after real actions.

הנקודות מתחילות מ־0 ונצברות רק אחרי פעולות אמיתיות.

| Action | Points | Hebrew |
|---|---:|---|
| Complete workout | 20 | סיום אימון |
| Complete each meal | 5 | סימון כל ארוחה |
| Complete all meals | Bonus 10 | בונוס על כל הארוחות |
| Add water cup | 2 | הוספת כוס מים |
| Reach daily water goal | Bonus 10 | בונוס עמידה ביעד מים |
| Complete daily task | 5 | השלמת משימה יומית |
| Complete all daily tasks | Bonus 15 | בונוס על כל המשימות |

Important:

- Each reward should be given once per day.
- Buttons should not allow duplicate rewards for the same action.
- If action already completed, show a friendly message.

חשוב:

- כל תגמול ניתן פעם אחת ביום בלבד.
- אין לאפשר צבירת נקודות כפולה על אותה פעולה.
- אם פעולה כבר הושלמה, יש להציג הודעה נעימה.

---

## 11. Workout Section / אזור אימון

### Features / יכולות

- Daily workout plan
- Exercise list
- Exercise explanations
- Workout timer
- Complete workout button
- Points only after completion

- תוכנית אימון יומית
- רשימת תרגילים
- הסברים על תרגילים
- טיימר אימון
- כפתור סיום אימון
- נקודות רק אחרי סיום

### Example Workout / דוגמת אימון

English:

```text
Today's Workout
1. Warm-up march — 2 minutes
2. Squats — 3 sets of 10
3. Wall push-ups — 3 sets of 8
4. Glute bridges — 3 sets of 12
5. Stretching — 3 minutes
```

Hebrew:

```text
האימון של היום
1. חימום במקום — 2 דקות
2. סקוואטים — 3 סטים של 10
3. שכיבות סמיכה על קיר — 3 סטים של 8
4. גשר ישבן — 3 סטים של 12
5. מתיחות — 3 דקות
```

Safety tone:

- Focus on control, not speed.
- Stop if something hurts.
- Choose comfortable movement.

שפה בטוחה:

- להתמקד בשליטה ולא במהירות.
- לעצור אם משהו כואב.
- לבחור תנועה שנוחה לגוף.

---

## 12. Nutrition Section / אזור תזונה

Daily meal tracking:

- Breakfast
- Lunch
- Healthy snack
- Dinner

מעקב ארוחות יומי:

- ארוחת בוקר
- ארוחת צהריים
- נשנוש בריא
- ארוחת ערב

### Supportive Message / הודעה תומכת

English:

```text
Aim for balance: something nourishing, colorful, and satisfying.
No need to be perfect — consistency matters.
```

Hebrew:

```text
כווני לאיזון: משהו מזין, צבעוני ומשביע.
לא צריך להיות מושלם — התמדה היא מה שחשוב.
```

Avoid:

- Calories
- Diet pressure
- Weight-loss language
- Body-shaming language

להימנע מ:

- קלוריות
- לחץ של דיאטה
- שיח על ירידה במשקל
- שפה שלילית כלפי הגוף

---

## 13. Water Tracker / מעקב מים

### Features / יכולות

- Add water cup button
- Daily cup count
- Progress bar
- Daily target: 8 cups
- Bonus reward when goal is reached

- כפתור הוספת כוס מים
- ספירת כוסות יומית
- פס התקדמות
- יעד יומי: 8 כוסות
- בונוס כאשר מגיעים ליעד

### English Layout

```text
Water Today 💧
0 / 8 cups
[ progress bar ]
[ + Add Cup ]
```

### Hebrew Layout

```text
מים היום 💧
0 / 8 כוסות
[ פס התקדמות ]
[ + הוספת כוס ]
```

---

## 14. Daily Tasks / משימות יומיות

Tasks:

1. Complete workout
2. Drink enough water
3. Eat balanced meals
4. Sleep well
5. Personal self-care time

משימות:

1. להשלים אימון
2. לשתות מספיק מים
3. לאכול ארוחות מאוזנות
4. לישון טוב
5. זמן אישי לעצמי

### Suggested Logic / לוגיקה מוצעת

Automatically completed:

- Workout task when workout is completed
- Water task when water goal is reached
- Balanced meals task when all meals are completed

Manually completed:

- Sleep well
- Self-care time

השלמה אוטומטית:

- משימת אימון לאחר סיום אימון
- משימת מים לאחר הגעה ליעד
- משימת ארוחות לאחר סימון כל הארוחות

השלמה ידנית:

- שינה טובה
- זמן אישי

---

## 15. Achievement System / מערכת הישגים

All achievements are locked at the beginning.

כל ההישגים נעולים בהתחלה.

| Achievement | Unlock Condition | Hebrew |
|---|---|---|
| New starter | First real completed action | התחלה חדשה |
| 7 day streak | Streak reaches 7 | רצף של 7 ימים |
| 100 points | Points reach 100 | 100 נקודות |
| 30 days consistency | Streak reaches 30 | 30 ימי התמדה |

### Locked State / מצב נעול

English:

```text
🔒 New Starter
Complete your first action to unlock.
```

Hebrew:

```text
🔒 התחלה חדשה
השלימי פעולה ראשונה כדי לפתוח את ההישג.
```

### Unlocked State / מצב פתוח

English:

```text
🏆 New Starter
Unlocked! You completed your first healthy habit.
```

Hebrew:

```text
🏆 התחלה חדשה
נפתח! השלמת את ההרגל הבריא הראשון שלך.
```

---

## 16. Streak Logic / לוגיקת רצף

Streak starts at 0 and should not start automatically.

הרצף מתחיל מ־0 ולא מתחיל אוטומטית.

### Daily Success Condition / תנאי הצלחה יומי

A day counts as successful if at least one of these is true:

- Workout completed
- Water goal completed
- At least 3 daily tasks completed

יום נחשב מוצלח אם לפחות אחד מהתנאים מתקיים:

- אימון הושלם
- יעד מים הושלם
- לפחות 3 משימות יומיות הושלמו

### Streak Rules / כללי רצף

- If there is no previous successful day, set streak to 1.
- If last successful day was yesterday, increase streak by 1.
- If a day was missed, reset streak to 1 after the next successful day.
- Initial streak remains 0.

- אם אין יום מוצלח קודם, הרצף הופך ל־1.
- אם היום המוצלח האחרון היה אתמול, הרצף עולה ב־1.
- אם יום פוספס, הרצף יתאפס ל־1 לאחר יום מוצלח חדש.
- הרצף ההתחלתי נשאר 0.

---

## 17. Daily Reset / איפוס יומי

When a new day starts, reset only daily data.

כאשר מתחיל יום חדש, מאפסים רק נתונים יומיים.

### Reset / מתאפס

- Workout completion
- Meals completion
- Water cups
- Daily tasks
- Daily reward flags

- סיום אימון
- סימון ארוחות
- כוסות מים
- משימות יומיות
- סימוני תגמול יומיים

### Keep / נשמר

- Username
- Avatar/profile picture
- Selected language
- Total points
- Streak
- Achievements

- שם משתמשת
- אווטאר / תמונת פרופיל
- שפה נבחרת
- סך נקודות
- רצף
- הישגים

---

## 18. Design Direction / כיוון עיצובי

Modern, clean, feminine, professional, friendly and fun.

מודרני, נקי, נשי, מקצועי, ידידותי ומהנה.

### Color Palette / צבעים

```css
:root {
  --pink-light: #fce7ef;
  --pink-main: #f7b6c8;
  --pink-dark: #d86f93;
  --beige: #f7efe5;
  --white: #ffffff;
  --text: #4a3f45;
  --green-soft: #b7dfc6;
  --gold: #f4c95d;
}
```

### UI Style / סגנון ממשק

Use:

- Rounded cards
- Soft shadows
- Large mobile buttons
- Gentle gradients
- Friendly icons and emojis
- Small animations
- Progress bars
- Supportive messages

להשתמש ב:

- כרטיסים מעוגלים
- צללים רכים
- כפתורי מובייל גדולים
- גרדיאנטים עדינים
- אייקונים ואימוג׳ים ידידותיים
- אנימציות קטנות
- פסי התקדמות
- הודעות תומכות

---

## 19. Animation Plan / תכנון אנימציות

Small animations should appear when:

- Points are earned
- A task is completed
- An achievement unlocks
- Water goal is reached
- Workout is completed

אנימציות קטנות יופיעו כאשר:

- מתקבלות נקודות
- משימה הושלמה
- הישג נפתח
- יעד מים הושלם
- אימון הושלם

### Example Text / דוגמת טקסט

English:

```text
+20 points 🌟
Great job! You showed up for yourself today 💕
```

Hebrew:

```text
+20 נקודות 🌟
כל הכבוד! בחרת בעצמך היום 💕
```

### CSS Animation Example / דוגמת CSS

```css
@keyframes pop {
  0% { transform: scale(0.8); opacity: 0; }
  50% { transform: scale(1.1); opacity: 1; }
  100% { transform: scale(1); opacity: 1; }
}
```

---

## 20. Suggested HTML Structure / מבנה HTML מוצע

```html
<body>
  <div id="app">
    <section id="setupScreen"></section>
    <section id="homeScreen"></section>
    <section id="workoutScreen"></section>
    <section id="nutritionScreen"></section>
    <section id="waterScreen"></section>
    <section id="tasksScreen"></section>
    <section id="achievementsScreen"></section>
    <section id="profileScreen"></section>
    <nav id="bottomNav"></nav>
  </div>
</body>
```

---

## 21. JavaScript Function Plan / תכנון פונקציות JavaScript

```js
loadApp();
saveData();
setLanguage(lang);
t(key);
showScreen(screenName);
createProfile();
renderApp();
renderHome();
renderWorkout();
renderNutrition();
renderWater();
renderTasks();
renderAchievements();
renderProfile();
addPoints(amount, reason);
completeWorkout();
completeMeal(mealName);
addWaterCup();
completeTask(taskName);
checkAchievements();
checkDailyReset();
updateStreak();
showPointAnimation(amount);
resetProfile();
```

### Translation Helper / פונקציית תרגום

```js
function t(key) {
  return translations[data.language]?.[key] || translations.en[key] || key;
}
```

---

## 22. User Experience Flow / זרימת משתמשת

### First Use / שימוש ראשון

```text
Open app
→ Setup profile
→ Choose language
→ Home page
→ All progress starts at zero
→ User completes first action
→ Points increase
→ Achievement may unlock
```

```text
פתיחת האפליקציה
→ הקמת פרופיל
→ בחירת שפה
→ מסך בית
→ כל ההתקדמות מתחילה מאפס
→ המשתמשת משלימה פעולה ראשונה
→ נקודות עולות
→ הישג יכול להיפתח
```

### Daily Use / שימוש יומי

```text
Open app
→ Home page
→ See today’s goals
→ Track workout, meals, water, sleep and self-care
→ Earn points honestly
→ Build streak over time
```

```text
פתיחת האפליקציה
→ מסך בית
→ צפייה ביעדים של היום
→ מעקב אחרי אימון, ארוחות, מים, שינה וזמן אישי
→ צבירת נקודות בצורה אמיתית
→ בניית רצף לאורך זמן
```

---

## 23. Complete Working App Requirements / דרישות לאפליקציה עובדת מלאה

The final HTML app should include:

- Multiple screens
- Bottom navigation
- First-time profile setup
- Profile picture upload or avatar selection
- HE/EN language switch
- Saved language preference
- RTL support for Hebrew
- LTR support for English
- User data storage with `localStorage`
- Daily reset logic
- Workout section with timer
- Nutrition tracker
- Water tracker
- Daily task tracker
- Points system
- Achievement system
- Progress tracking
- Real interactive buttons
- Small animations
- Mobile-friendly design

האפליקציה הסופית צריכה לכלול:

- מספר מסכים
- ניווט תחתון
- הקמת פרופיל בפתיחה ראשונה
- העלאת תמונת פרופיל או בחירת אווטאר
- החלפת שפה עברית/אנגלית
- שמירת שפה נבחרת
- תמיכת RTL בעברית
- תמיכת LTR באנגלית
- שמירת נתונים ב־`localStorage`
- לוגיקת איפוס יומי
- אזור אימון עם טיימר
- מעקב תזונה
- מעקב מים
- מעקב משימות יומיות
- מערכת נקודות
- מערכת הישגים
- מעקב התקדמות
- כפתורים אינטראקטיביים אמיתיים
- אנימציות קטנות
- עיצוב מותאם מובייל

---

## 24. Must Avoid / דברים שאסור לכלול

Do not include:

- Fake progress
- Fake points
- Fake streak
- Fake achievements
- Pre-filled completion
- Weight-loss pressure
- Calorie tracking
- Body comparison
- Negative body language
- Harsh fitness language

אין לכלול:

- התקדמות מזויפת
- נקודות מזויפות
- רצף מזויף
- הישגים מזויפים
- סימונים מלאים מראש
- לחץ לירידה במשקל
- מעקב קלוריות
- השוואות גוף
- שפה שלילית כלפי הגוף
- שפה קשוחה מדי סביב כושר

---

## 25. Final App Personality / אישיות האפליקציה

The app should sound:

- Encouraging
- Warm
- Friendly
- Calm
- Motivating
- Non-judgmental

האפליקציה צריכה להישמע:

- מעודדת
- חמה
- ידידותית
- רגועה
- מחזקת מוטיבציה
- לא שיפוטית

### Example Messages / הודעות לדוגמה

English:

```text
Great job! You earned 20 points 🌟
You showed up for yourself today 💕
One healthy step completed!
Progress is built one small habit at a time.
```

Hebrew:

```text
כל הכבוד! צברת 20 נקודות 🌟
בחרת בעצמך היום 💕
השלמת צעד בריא אחד!
התקדמות נבנית מהרגל קטן בכל פעם.
```

---

## 26. Recommended File Name / שם קובץ מומלץ

For the planning document:

```text
imunromi_app_plan_he_en.md
```

For the final working app:

```text
imunromi.html
```

---

## 27. Next Build Step / שלב בנייה הבא

The next step is to create the full working `imunromi.html` file using this plan, including:

- Complete HTML
- CSS
- JavaScript
- Hebrew/English translation dictionary
- Local storage
- Interactive screens
- Timer
- Points and achievements
- RTL/LTR support

השלב הבא הוא ליצור את קובץ `imunromi.html` המלא לפי התוכנית הזו, כולל:

- HTML מלא
- CSS
- JavaScript
- מילון תרגום עברית/אנגלית
- שמירת נתונים מקומית
- מסכים אינטראקטיביים
- טיימר
- נקודות והישגים
- תמיכת RTL/LTR
