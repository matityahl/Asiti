# עשיתי – סקירת האפליקציה (לקריאה בתחילת כל שיחה)

עודכן: 7 בדצמבר 2026, לילה (**סבב "תממש הכל"** – אגף הרשימות, "הפעם והבאות", יואב יום 2, הגיס – למטה). קודם: 7 בדצמבר, ערב (**התאריכים מחדש, כמו בטודואיסט** – "תאריכים כמו בטודואיסט" למטה; מחליף כל מה שכתוב על תאריכים בהמשך). קודם: 6 בדצמבר, לילה (**תזמון במיון ובשפה חופשית** – "סבב 6 בדצמבר, לילה" למטה. הערה: הקוד במאגר סונכרן מהגרסה החיה `1796600322-9654`, שכוללת את גרסת המחשב v2 שכבות 1–2 – הסקירה כאן עוד לא מתארת אותן במלואן). קודם: 3 בדצמבר, 19:50 (**מורה ותלמיד**: Claude לצד הניחוש המקומי, טבלת למידה, יומן אמינות ומסך "אמינות", תגיות, תחום פרויקט, ספריית איורים, איורים במודל המהיר, שני באגים בכרטיס המיון – "סבב 3 בדצמבר, 19:50" למטה; וכל הפניות ל־Claude – "פניות ל־Claude"). קודם: 18:25 (**מיון מהיר**: כרטיס הצעה, ניחוש מקומי, "לאן" אחד, החלקה ובחירה מרובה בדלי, והלוכד); 17:50 (כל הסוגים בחלון הפעולה, "מעקב" במיון, "הפעולות הבאות": מיקום/גרירה/סינון); 14:35 (חזרה מדויקת בסקירה, "עכשיו" מהסקירה, תאריך פרויקט בסקירה, סוג פריט); 10:37 (השחף החזיתי – "השחף" למטה); 10:05 (מסך הפרויקטים מחדש); 09:40 (גרירה בלחיצה ארוכה, חלון פעולה נקי, מקלדת); 09:20 – אזכורי אנשים ואבני דרך כחרוז; 01:00–02:30 (סבב גדול – "סבב 3 בדצמבר"). סבב ניקיון 2 בדצמבר (`claude/cleanup.md`, `claude/archive.md`).

> **6 בדצמבר, ערב:** גרסת המחשב שכבות 1–2 (`desk2`; שכבה 2 – היום/יומן, מתאר תחום, ממתין, דף אדם, גרירה לסרגל, בחירה של כמה, חיפוש – `docs/desktop-v2.md`), הסיור בשיטה (`TOUR`) ושם הפרויקט בכרטיס (`pfxFill` – השם בקטן בשורה מעל הפעולה, בכל התצוגות) – ראו `docs/pending.md`.

> **הערת המאגר (6 בדצמבר 2026):** המסמך הזה מתאר את המצב עד 3 בדצמבר, 19:50. מה שנוסף אחר כך – ב־`docs/pending.md` ובמסמכי הסבבים. הפניות לנתיב `claude/…` = מסמכי הפרויקט ב־claude.ai; מה שהועתק למאגר נמצא ב־`docs/` באותו שם. הגרסה החיה של הארטיפקט ביום ההעברה: `1796566471-142c`.

## מה נוסף מאז (מעודכן לסבב שכבה 1)
- **גרסת המחשב (מעטפת v2):** `desk2()`, `body.desk2`, הסרגל `#deskNav` (`renderDeskNav`), שורות `.dr` (`dkRow`, `dkCard`, `dkWherePicker`), `renderDeskNext`, דף פרויקט `#p:<id>` (`dkPid`, `renderDeskProject`), הדלי (`dkBucketRow`, `dkBucketCard`, `dkAccept`, `dkSaveSort`), מקשים `dkKey`. בזמן סקירה – התצוגה הישנה. פירוט: `docs/round-desk2.md`, התוכנית: `docs/desktop-v2.md`. הקוד בבלוק "The computer, v2" לפני `boot();`, ה־CSS בבלוק "the computer, v2" בסוף הסגנון הראשי.
- **סקירת עיצוב למחשב (7 בדצמבר, ערב):** `--dk-w` (עמודה אחת), `dkTitleOn` (כותרת לדלי ולמבט על), `header.top` מוסתר במעטפת, `.dn-new` ("+ חדש" בסרגל), `.dk-ksel` (סוג הפרויקט), `.dr-tabh`. פירוט: `docs/desktop-v2.md`.
- **שם הפרויקט לפני הפעולה:** `pfxFill`; `stepRow(..., {proj})`.
- **סיור בשיטה:** `TOUR`, `openTour`, `tourGo`, `tourClose`, `tourOffer`, `#tourLayer` (localStorage `gtd-tour`).

## שמות
- **"הלוכד"** = אפליקציית האנדרואיד שמותקנת בטלפון ללכידה (Kotlin, `app.funnel`; פעם "החלונית").
- **"עשיתי"** = הדף (הארטיפקט). הלוכד גם פותח אותו בחלון משלו (`WebActivity`).
- סוגי פרויקט (`KINDS`): **פרויקט** (`project`), **שוטף** (`routine`, פעם "שגרה"), **רשימה** (`list`). **"שגרות"** = `moments` (פעם "מזדמנות") – דברים קבועים שלא בשום רשימה, רק במסך עכשיו.
- **"הכל"** = החלון `#birdDlg` (תצוגת ההיררכיה; פעם "ממעוף הציפור"). **"ממעוף הציפור"** = ביטוי של הסקירה בלבד.
- **"המקומי" / "התלמיד"** = הניחוש בלי AI (`sgGuess` + טבלת הלמידה). **"המורה"** = Claude.

## איפה היא נמצאת
- ארטיפקט: slug `25c90048-f6e8-4693-a41c-13e5e719b664` (כותרת "עשיתי"). גרסאות קודמות: `1796320227-a589` (3 בדצמבר, 19:50), `1796314982-75aa`, `1796314775-807c`, `1796312896-99c4`, `1796301319-2c78`, `1796287014-8645`, `1796285109-dce9`, `1796283862-9169`, `1796283518-4c0a`, `1796282289-d4b0`.
- קובץ HTML אחד (ב־6 בדצמבר כ־8,350 שורות, ~700KB). CSS בראש הקובץ (הסגנון הראשי נסגר ב־`</style>` שלפני `<div class="app"`; יש עוד `</style>` מוקדם), וכל ה־JS בסקריפט אחד בסוף.
- **איך עורכים:** עורכים את `index.html` במאגר (סקריפט פייתון עם החלפות מדויקות שבודק שכל מחרוזת נמצאה מספר הפעמים הצפוי, או עריכה ישירה), בודקים תחביר עם `node --check` (ו־Playwright מקובץ מקומי: בלי `window.claude` האפליקציה רצה על localStorage, מתחילה בלי פרויקטים – `addProject(name, areaId, kind)`, `addStep(pid,text)`, `Actions.add(null,text)` לדלי, `ensurePerson(name)`; `tab='inbox'; render()`; `openTriage(id)`; `openReview(); rvGo(n)` לשלב בשבועית, `openQuickReview()` למהירה; **Claude מדומה:** `sample=f` כש־`f.json=async(prompt,opts)=>({...})`), ומפרסמים לארטיפקט עם `publish_files`. כלי עזר שהוכח: מחיקת הצהרות עליונות לפי שם עם `acorn` (טווחי AST), ובדיקת CSS מת עם `postcss`. (Playwright: לא לרוקן את `body` – ה־CSS יושב בו.)
- הנתונים ב־db של הארטיפקט (collections: `projects`, `areas`, `actions`, `settings`). ללא db – localStorage.
  - **נתונים לכל משתמש (6 בדצמבר):** הבעלים (`user.isOwner()`) עובד על האוספים האלה. מי שהארטיפקט משותף איתו מקבל אזור פרטי `data/users/<id>`, אוסף אחד שבו המסמך `<אוסף>_<id>` מייצג את המסמך `<id>` באוסף `<אוסף>`. **כל גישה ל־db עוברת דרך `col(name)`** (לא `db.collection`): אצל משתמש אחר `col` מחזיר עטיפה עם `doc` ו־`onSnapshot`, ומאזין אחד מחלק את המסמכים לפי הקידומת. אין `user`/`id` אצל משתמש שאינו הבעלים → localStorage. כללי ה־db: האוספים הראשיים `read/write:"owner"`; `data/users/{self}` – `read:"view"`, `write:"interact"`. **צופה בלבד לא יכול לכתוב בכלל (מגבלת הפלטפורמה): צריך לשתף ברמה שמאפשרת כתיבה.**
- יכולות: `sample` (עם `images:true`), `assets`, `user` (מ־6 בדצמבר – מי הבעלים), `mcp` (Todoist find-tasks – ייבוא אוטומטי בלבד; Google Sheets get_values / batch_clear_values / update_values / update_spreadsheet; Google Calendar list_events, ומ־4 בדצמבר גם create_event).
- **הלוכד:** הריפו הפרטי **`matityahl/Games`**, ענף **`claude/gtd-project-manager-app-6isx6m`**, תיקייה `funnel/`. כל push ל־`funnel/android` בונה APK ב־Actions (release `funnel-latest`, `asiti.apk`; קישור הורדה: https://github.com/matityahl/Games/releases/download/funnel-latest/asiti.apk – ריפו פרטי, צריך להיות מחובר ל־GitHub). push: `git clone --depth 1 -b <ענף>`, `git -c push.negotiate=true push`. בדיקת בנייה: `gh run list -R matityahl/Games -b <ענף>`, שגיאות: `gh run view <id> --log-failed | grep " e: "`. אין Android SDK בסביבה – הבנייה ב־CI היא הבדיקה.

## הלוכד (אנדרואיד, Kotlin + Compose, `app.funnel`)
- `WebActivity`: האפליקציה הראשית (WebView). קיצורים: הוספה, הכתבה, צילום, הגדרות. **מיקום:** הרשאת מיקום רגילה; ב־onResume וכל ~5 דקות – `Place.check`.
- **שלושה נתיבי הזנה:** הקלדה (`CaptureActivity`, עם "למיין עכשיו": `SortPanel`/`SortState`, הבחירות כ־JSON בעמודת `hint`; ניחוש מ־`Guess.kt` עם טבלת הלמידה, זיכרון `SortMemory` – ראו סבבים 18:25 ו־19:50); הכתבה (`DictateActivity`); צילום מסך (`ShotActivity`/`ShotService` – mediaProjection, שואל בכל צילום; `ShareActivity`).
- `Queue`, `Shots`, `Sender`, `SendWorker`, `Lists` (`doGet?what=lists`; kinds: area / project / routine / list / person / **learn** – `Lists.cached` מסנן את learn, `Lists.learn(c)` מחזיר מילה → (מפתח → משקל)), `Place` (רשת בלי GPS, 300 מ').
- `apps-script/Code.gs` (פרויקט עצמאי "עשיתי", ראו `docs/pending.md`): `Captures` = time | id | text | hint | kind. `Shots`. `Place` = time | place (home/work/way/none). `Lists` = id | kind | name | area | hue (לאדם: area = כינויים; ל־learn: id = מילה, name = מפתח, area = משקל). בגיליון גם `Log` ו־`Learn` – הדף כותב אותן ישירות, לא דרך הסקריפט. אחרי שינוי בסקריפט – לפרסם גרסה חדשה של אותה פריסה.

## סבב "תממש הכל" (7 בדצמבר, לילה – 20:00 ואילך)
מתיתיה: "תממש הכל". מומשו: אגף הרשימות, "רק הפעם / הפעם והבאות", רשימת יואב יום 2, והפידבק של הגיס.

### אגף הרשימות
- **לשונית חמישית "רשימות"** (`#tabs` `data-t="lists"`, hash `#lists`, `tab="lists"`; במחשב – "רשימות" בסרגל אחרי "ממתין"). `renderLists(view)`: שורת "+ רשימה חדשה" (`#lwNew` → `addProject(שם, null, "list")`), שורה לכל רשימה (`.lw-row`: שם, "מקושרת: …", מספר הפריטים הפתוחים או "ריקה"), לחיצה = `openProject`. `listsAll()` – כל הרשימות, החדשה ראשונה.
- **רשימה לא בתחום:** בבניית `byArea` (`render`, `renderBird`, `renderBirdMap`) רשימות לא נכנסות. לכן הן לא במפה, לא בדף התחום, לא בסרגל במחשב, ו**הפריטים שלהן לא ב"הפעולות הבאות"** (גם לא עם תאריך). בדף הרשימה במחשב – הפירור "רשימות" ובלי "העברה לתחום…". בכרטיס המיון ובבורר "לאן" – פריט ברשימה לא דורש תחום, וכל הרשימות מוצעות בלי סינון לפי תחום.
- **קישור:** `action.list` / `project.list` = מזהה רשימה. `listLinkRow(id, proj)` – "+ רשימה מקושרת" / "<שם> · N · ביטול הקישור" (בחלון הפעולה, בשער הפרויקט בטלפון ובשורת הפרטים של דף הפרויקט במחשב); `listPick` – בחירה או רשימה חדשה. `listChip(a)` – סמל רשימה + מספר בשורה (`stepRow`, `dkRow`) ובכרטיס "עכשיו"; לחיצה פותחת את הרשימה. בדף הרשימה – `listLinksLine` ("מקושרת ל: …").
- **פעולה מקושרת לרשימה ריקה לא נראית:** `listIdle(a)` נכנס ל־`isHidden` – בלי פריטים פתוחים היא יוצאת מכל הרשימות ומ"עכשיו", וחוזרת כשנכנס פריט.
- **"לקנות X (ב־Y)" → לרשימה:** `buyParse(t)` → `{item, place}` (Y רק ממקום מוכר – `BUY_PLACES`: סופר, מכולת, פארם, שוק… – או משם של רשימה קיימת). `buyList(place)` – רשימה לפי שם המקום, או זו שמקושרת ל"ללכת ל<מקום>", או רשימת הקניות. ב־`sgGuess`: `kind:"item"`, `g.buy`, השם הנקי `X` (`g.clean`), ובלי רשימה – `g.newList` ("קניות" / "קניות בסופר"). `S.buy` – Claude לא דורס (`sgTeachApply`). בשמירה – `listEnsureAction(lid, place)`: אם אין פעולה פתוחה מקושרת – נוצרת "ללכת לסופר" (או "לקנות: <שם הרשימה>") בתחום של הרשימה, ואם אין – "בית ומשפחה" / התחום הראשון. המשפט בכרטיס: "פריט ברשימת קניות". **שום דבר לא יוצא מהדלי בלי "✓ אישור".**
- סמל חדש `list` ב־`SVG_ICONS`. תחנת הסיור "תחומים, שוטף ורשימות" עודכנה.

### "רק הפעם / הפעם והבאות" בחוזרת
- `openDatePicker`: כששומרים תאריך אחר לפעולה חוזרת קיימת (לא "מאז שעשיתי", אותו חוק) – במקום לשמור, החלון שואל (`scopeBox`, `.dp-scope`): "רק הפעם" (ההתנהגות הקודמת – `slot`) · "הפעם והבאות" (`recurShift(r, מהיום הקבוע, ליום החדש)`: היום בשבוע שזז מוחלף בחדש – "כל רביעי" → "כל חמישי"; "יום X ה־N" עובר ליום החדש; "היום האחרון" יורד אם היום החדש לא אחרון; חוק פשוט נספר מהתאריך החדש) ו־`slot:null` (`Actions.setDue` מעביר `slot`). "ביטול" מחזיר את התאריך.

### רשימת יואב, יום 2
- `buildSortPanel`: לחיצה על שדה בלוח (שם אדם, פרויקט חדש) מכניסה את הפוקוס אליו; "+ אדם"/"+ פרויקט חדש" ממקדים את השדה (`S.focusIn`, `data-fin`); Enter בשדה לא שולח פריט שעוד לא ממוין.
- **שפת מיון אחת:** "למיין עכשיו ←" בהוספה המהירה מוסיף את הפריט ופותח את כרטיס המיון (המשפט) – כמו בדלי, ואחרי המיון ההוספה המהירה נפתחת שוב. הלוח הישן בשבבים כבר לא נפתח מההוספה המהירה (נשאר בקוד – `buildSortPanel`).
- **"עכשיו" לא ריק:** `nowProposal()` – אחרי "עשיתי" הבאה באותו פרויקט (`nowLastPid`), אחרת ההצעה הטובה (`suggestions`), אחרת הראשונה ב"הפעולות הבאות". כרטיס "הבאה בתור" עם "לעשות את זה" · "החלפה" (טלפון – `renderNow`, מחשב – `renderDeskToday`, `.dk-offer`). אחרי "הסר" (`focus.idle`) – כמו קודם. בלי פעולות בכלל – `emptyState`.
- **פרויקט שהפעולה היחידה בו היא שמו:** `namePlaceholder(pid, text)` / `dropPlaceholder` – הפעולה הראשונה שנוספת (ב־`Actions.add` או `Actions.setProjects`) תופסת את מקומה והישנה נמחקת.
- **ניחוש אדם:** `g.whoCand` – שם בתחילת המשפט לפני "צריך/צריכה/אמור/תחזיר…", או אחרי "אצל/של". כשבוחרים "ממתין" ביד – ממולא (`sortFollowDate`).
- **הלמידה מתקנת:** `learnMoved(aid, to)` – העברה ביד (שיוך, "לאן" במחשב, גרירה לסרגל): המקום והתחום החדשים +2, הישנים 1.5−. `learnProjMoved` – "העברה לתחום" של פרויקט.
- קטנות: במחשב שורה פתוחה לא מראה את התאריך/תגיות מעל הכותרת; בטלפון "+ אבן דרך" במילים; מתחת לבורר הסוג בשער – שורה שמסבירה את הסוג (`KIND_HINT`, גם כ־`title`).
- **לא שוחזר:** "חיסון שפעת לאלה" חסרה בטלפון – היא כן מופיעה; פעולה בלי פרויקט מוצגת ב־`textarea`, שהטקסט שלה לא נקרא ב־`innerText` של הבדיקה (טעות בבדיקה). לחיצות עכבר אמיתיות על "למיין עכשיו"/"ממתין"/"למי?" – עבדו ב־Chrome (Playwright, לחיצות אמיתיות).

### הפידבק של הגיס
- **ניווט תחתון:** אייקון מעל תווית (`TAB_ICO`, `tabFill`), רוחב אחיד, הפעיל בצבע עם "גלולה" מאחורי האייקון, גובה 56px; מונה הדלי כתג על האייקון. "הפעולות הבאות" בלשונית – "הבאות" (התווית המלאה ב־`aria-label`). המחשב – בלי שינוי.
- **"עכשיו"** ככרטיס קדמי (`.now-card.front`), ומאחוריו "ערימה" של שני קצוות כשיש עוד ב"אחר כך" (`.stack`).
- **מצבים ריקים אחידים:** `emptyState(ico, title, line)` (`.empty-st`) – עכשיו, הפעולות הבאות (טלפון ומחשב), דלי, ממתין, תחום ריק, רשימות.
- **שכבות רקע:** `--raised` (חלונות, ההוספה המהירה, תפריטים) מעל `--surface` (כרטיסים) מעל `--bg`.
- **טכני:** בטלפון (`pointer:coarse`) כל שדה 16px לפחות; `enterkeyhint="done"` לכל שדה טקסט בלי רמז (`focusin`); מסגרת פוקוס בלשוניות; טעינה – ספינר ושורות skeleton; שגיאת טעינה – `paintLoadErr` עם "לנסות שוב". **"אחורה" סוגר** תפריט / הוספה מהירה / חלון: `backAdd(k)` דוחף צעד להיסטוריה, `backDone(k)` מוריד אותו כשנסגר ביד, `popstate` סוגר את העליון (`backSkip`, `backInPop`).
- לא נעשה: איחוד מלא של סט האייקונים/רדיוסים/גדלים (נעשה מה שנגעתי בו); ביצועים.

## חלון התאריך בטלפון (7 בדצמבר, ערב, אחרי בדיקה של מתיתיה)
- "Enter לשמירה" הוחלף בכפתור "שמירה" (`.dp-ok`, `ff.requestSubmit()`) בשורת הקריאה – בטלפון אין Enter בעין. Enter עדיין עובד.
- כשהקורא המקומי כבר קרא משהו, Claude נשאל בשקט אחרי הפסקה (1.1 שניות). עכשיו רואים את זה: "✨ בודק…" ליד הקריאה עד שהוא עונה (`freeBusy`). אם הוא קורא אחרת – הקריאה שלו מחליפה (✨ על "שמירה"); אם הוא מסכים או לא עונה – נשארת המקומית בלי סימן.
- `whenParse`: "מחר ובכל שני" – ה"ו" לפני "כל" יורד (גם ב־`whenRecur`), והיום שנאמר לפני ה"ו" הוא הפעם הראשונה כמו שהוא (`andDay`), ואחריו לפי החוק. "כל שני החל ממחר" – נצמד לשני הראשון (באג ישן: חזרה שבועית ביום אחד לא נצמדה).

## מחיקה בסקירות (7 בדצמבר, ערב)
- `rvDel(a, key)` – כפתור "למחוק" (`rvSure`: לחיצה שנייה "בטוח? למחוק") בשלבי "ממתינים" (`waiting`) ו"להיום" (`dated`), בסוף שורת הכפתורים. מוחק את הפריט לגמרי (`store.deleteAction`, גם כשהוא בכמה פרויקטים), "בטל" מחזיר (`setUndo` restore), והסקירה עוברת לפריט הבא (`rvHandle`).
- "הפעולות הבאות": הרשימה שמאחורי הסקירה – בטלפון לחיצה פותחת את הכרטיס (שם "למחוק"), במחשב קליק ימני פותח את התפריט (פח). לא נוסף כפתור.
- רעיונות ופרויקטים – כבר היה "למחוק".

## תאריכים כמו בטודואיסט (7 בדצמבר, ערב) – **מחליף את כל מה שנכתב למטה על תאריכים**
מתיתיה: "למחוק את כל החלק הזה ולבנות מחדש על פי המודל של טודואיסט". כל מה שמתואר בהמשך המסמך על "ביום", דדליין/מעקב כסוגי תאריך, "הסתר עד", "מתי זה יופיע במערכת?", `openDateLinear`/`recurBox`, `whenAppear`, `datesV2`, `noPlan`, `hideObj`/`onDay*`/`dayBound`/`dayMissed`, `recurMove`/`regularDates` – **נמחק** (בהיסטוריה של git).
- **הנתונים (פעולה):** `due:{d:"YYYY-MM-DD", t?:"HH:MM"}` – תאריך אחד לכל פריט; `recur` (כמו קודם: `n,u,wd,nth,dow,last,heb,from,end`); `show: "always" | "date"` – ברשימות כל הזמן או רק מהתאריך. בלי `show` – לפי הסוג (`showDef`): פעולה/פריט ברשימה – תמיד, ממתין – מהתאריך. **ממתין = `follow:true`** (+ `waiting` = אצל מי); התאריך שלו = מתי לבדוק שוב. `event` = השעה משוריינת ביומן (השבב פותח את האירוע). `slot` – כמו קודם (הזזה של פעם אחת בחוזרת).
- **הליבה** (בבלוק "Dates (7 Dec 2026…" לפני `nextActions`): `dueOf`, `isFollow`, `showDef`, `showOf`, `datesOf` (נגזר: לכל היותר `[{k:"follow"|"deadline", d, t}]` – השם "deadline" נשאר רק כשם פנימי), `minDue`, `hideUntil`/`isHidden` (רק מהתאריך והתאריך עוד לא הגיע), `parked` = `isHidden`, `showsByDate`. חזרה: `recurNextAfter`, `regularDay`, `withDay`, `spawnRecurrence`, `recurSkip`, `recurPause`, `slotPatch`. כתיבה: `Actions.setDue(id, {due, recur, show})` (חזרה בלי תאריך → הפעם הראשונה מהיום; תאריך או שעה שהשתנו → `event:null`), `Actions.setFollow(id, who, d)`, `unFollow()`.
- **ההמרה** (`legacyCleanup` → `oldDates(a, dates, hide)`, פעם אחת בטעינה, לפריטים פתוחים ולחוזרות שבוצעו): תאריך מעקב קודם, אחר כך דדליין, אחר כך "ביום". `hide {n:0}` ו־`hide {d}` בלי תאריך → `show:"date"`; כל `hide` אחר → תמיד. **`dueNorm`** ב־`store.setAction`/`updateAction` מתרגם צורה ישנה שעוד מגיעה (הלוכד, ביטול ישן) – ומדלג כשיש `due` בתיקון.
- **החלון** (`openDatePicker(aid, rect, x, draft)` – אחד לכל מקום; `draft = {due, recur, show, kind:"follow"?, dayOnly?, title?, focusFree?, onSave({due, recur, show})}`): שורת המילים (`.dp-free`, Enter = שמירה) ומתחתיה מה שנקבע (`.dp-read`); בחירות מהירות (`.dp-q`: היום · מחר · סוף השבוע (ו׳) · שבוע הבא (א׳) · בלי תאריך); חודש (`.dp-cal`, `‹ ›`, הפעמים הבאות של החזרה מסומנות); לחיצה = שמירה וסגירה. למטה (`.dp-foot`): **שעה** (שדה + 09:00/13:00/18:00), **חזרה** (כל יום · כל שבוע ביום X · ימי חול · כל חודש ב־N · כל שנה · "מותאם אישית…" – כל N ימים/שבועות/חודשים/שנים, ימי השבוע, ב־N/יום X ה־K/האחרון, לוח עברי, "נספר מהיום שעשיתי", מסתיים: אף פעם/בתאריך/אחרי N פעמים, והפעמים הקרובות), **תזכורת** (רק לפריט קיים; הלוכד מתריע). ומתג **"מופיע: תמיד · רק מהתאריך"** (`.dp-show`; ערך ששווה לברירת המחדל נשמר כ־`null`). `dpOpenK` = "recur"/"remind" פותח ישר. פרויקט ותאריך בדיקה של ממתין – `dayOnly` (בלי שעה/חזרה/מתג).
- **השפה החופשית** (`whenParse(text)` → `{due, recur, show}` / `{clear:true}` / null): היום, מחר, יום ה׳, 15/12, 15 בינואר, בעוד שבועיים, סוף החודש, סופ״ש (ו׳), שבוע הבא (א׳), חודש הבא, "בשעה 14:30" / "ב־10" ליד יום או בחזרה יומית/שבועית (שעה לבד – היום, או מחר אם עברה); כל יום/שבוע/שבועיים/חודש/שנה, כל שני ורביעי, ימי חול, כל 15 לחודש, כל ראשון לחודש (=ה־1), כל יום ו׳ האחרון בחודש, סוף כל חודש, כל שנה ב־3/4, "החל מ…", "עד …" (= הפעם האחרונה), "10 פעמים", "מאז שעשיתי"; "רק מהתאריך" / "תמיד" = `show`; "בלי תאריך". נעזר ב־`whenDate`/`whenTime`/`whenRecur`/`sgDate` (נשארו). **מורה ותלמיד** כמו קודם: נלמד (`whenLearnGet`) ← מיד; אחרת המקומי תוך כדי הקלדה, ו־`whenClaude` (JSON: `d,t,recur,show`) אחרי 1.1 שניות – כשהמקומי לא הבין, או לבדוק אותו (קורא אחרת → מחליף, "✨"). נשמר → `whenLearnPut` (`whenRel`: `off`/`dow+wk`, `t`, `recur`, `show`; שורות ישנות עם `k`/`hide` נקראות ב־`whenFromRel`). `recurClean` – חזרה שמגיעה מבחוץ.
- **מיון:** הטיוטה `S.dr = {due, recur, show}` (`DRAFT0`, `sgDr`); `sortFollowDate` – ממתין בלי תאריך מקבל שבוע, ויוצא ממנו כשהסוג משתנה (אם לא נבחר ביד); `draftDates(id, dr, who)`; `sgDateText(dr, kind)`. `sgGuess` – שעה מהטקסט ("מחר בשעה 14:30") נכנסת לתאריך; `whenStrip` מוריד גם "רק מהתאריך". Claude במיון (`TEACH_RULES`): `date:{d,t}`, `recur`, `show`.
- **תצוגה:** השבב (`dueChips`, `entryLabel`) – "היום", "מחר", "יום ד׳", "14 בדצמ׳" (+ שעה); ממתין – "לבדוק שוב …". צבע: היום – ירוק, עבר – אדום, השאר רגיל (`.due.dl`). בכרטיס הפעולה – גם "מופיע רק מהתאריך"/"מופיע תמיד" כשזה לא ברירת המחדל. "פריטים מוסתרים" → "מופיעים מהתאריך שלהם" (`hideBackLabel`: "מופיע מ־…").
- **הלוכד** עדיין שולח `dates:{plan|deadline|follow}`; `addFromHint` לוקח תאריך אחד (ומבין גם `due` – לעדכון עתידי של הלוכד). ייבוא מטודואיסט (`todoistDue`) מביא את התאריך.
- צילומים: `docs/img/dates-todoist.png`, `docs/img/dates-todoist-custom.png`.

## (ישן – הוחלף) חלון התאריך הלינארי (7 בדצמבר, בוקר)
- `openDateLinear(aid, rect, x, draft)` – החלון של פעולה (וגם הכרטיס במיון). `openDatePicker` עובר אליו תמיד, חוץ מקריאות עם `draft.kinds`/`draft.dayOnly` (תאריך בדיקה של ממתין, דדליין של פרויקט) – שם נשאר החלון הישן.
- **מלמעלה למטה:** משפט התוצאה `.dt-res` (`sentence()`, `rcText(d)`) · שורת השפה החופשית (`whenParse`/`whenClaude`, Enter שוב = שמירה; במחשב הסמן שם) · שורת בחירות `.dt-main`: **היום · מחר · בתאריך · בכל… · בלי**.
  - היום/מחר/יום בלוח השנה = לחיצה אחת, נשמר ונסגר (`oneTap`). כשיש חזרה – מזיזים את הפעם הבאה, והחזרה נשארת. "בתאריך" פותח מיד את לוח השנה (`pickDate`). "בלי" = הסרת כל התאריכים וסגירה.
  - **אין "ביום" ואין "ממתין" לבחירה.** התאריך היחיד בחלון (`K`): דדליין; בפעולה שהיא כבר ממתין (`dates.follow`, או `draft.main="follow"` מכרטיס המיון) – "לבדוק שוב" + "למי אני ממתין?"; "ביום" ישן (plan בלי דדליין) נשאר "ביום". "מחר"/"ביום ה'" בשפה חופשית (plan) = דדליין באותו יום + יופיע רק ביום עצמו (`hide {n:0}`).
- **"בכל…"** (`recurBox`): מתג **שבוע · חודש · שנה**. שבוע – שורת הימים (`wd` תמיד נשמר), "כל יום", "א'–ה'". חודש – לוח 1–31 + "אחרון" (`.dt-md`, `mdayNext`). שנה – התאריך + לועזי/עברי. **הפעם הראשונה נקבעת לבד** (`align`/`firstOf`/`recurOk`): אם התאריך לא מתאים לחזרה – הפעם המתאימה הקרובה מהיום. "הפעמים הקרובות", "אחר: כל כמה, מאיזה יום, עד מתי" (`moreRows`: מונה, יום X ה־N/האחרון בחודש, מהיום שעשיתי, סוף), "לא חוזרת".
- מתחת לתאריך: "שעה" ו"ביומן" (`.dt-extra`). שורה מקופלת **"מתי זה יופיע במערכת?"** = "הסתר עד" לשעבר (אותו `hide`): כבר עכשיו · ביום עצמו · יום/שבוע/חודש לפני · מתאריך… (בלי תאריך: מחר · שבוע הבא). בחוזרת – בכל פעם. "תזכורת" – כמו קודם.
- **"מתי זה יופיע" בשפה חופשית (7 בדצמבר):** `whenAppear(rest, out)` מטפל בפסוקית שמתחילה ב"מופיע/יופיע/להופיע (במערכת) (רק)…" (`whenParse` מפצל גם לפניה): "ביום עצמו" → `{n:0}`; "יומיים/שבוע/3 ימים לפני" → `{n,u}`; "מיום א' שלפניו" → `out.hideDow` (ביום אחד או חוזרת – נפתר ב־`freeApply` מול התאריך: מספר הימים בין יום א' ליום התאריך, `{n,u:"d"}`); "מה־15" → `{d}`; "כבר עכשיו" → `hideNow`. בלי חזרה ובלי "שלפני" – "מיום א'" = אותו יום א' כתאריך. `whenClaude` מחזיר גם `hide:{n,u}`. במשפט התוצאה: "יופיע מיום א' שלפני".
- **גם בטקסט של פריט חדש** (דלי, הוספה; 7 בדצמבר): `sgGuess` מריץ גם `whenParse` על הטקסט – חזרה → `g.recur` ודדליין בפעם הראשונה (`recurFirst(r)`, גלובלי); "מופיע…" → `g.hide` (`hideDow` נפתר מול התאריך). `sgApply` מכניס ל־`S.dr`. בכרטיס המיון: `sgDateText` – "↻ כל שבוע, ביום ב׳ · עד היום · מופיע מיום ה׳ שלפני" (`hideLabel(d,h)`, גלובלי). הטקסט של הפריט לא מקוצר.
- **חוזרת = עד היום שלה (7 בדצמבר, מתיתיה: "משימה שצריך לסיים כל שבוע עד רביעי, ומופיעה כל הזמן"):** חזרה על "ביום" (plan) הופכת לדדליין – בכרטיס המיון (`sgDr(a)`, בשלושת המקומות שבונים `S.dr`) ובחלון התאריך (בפתיחה). `sgApply` לא דורס תאריך של חוזרת בתאריך שנוחש בלי חזרה ("סוף היום" בשם הפריט); `sgTeachApply` לא דורס בכלל כשיש חזרה. התווית: `recurWhen(r,k)` – "כל שבוע, עד יום ד׳"; `sgDateText` מציג את החזרה פעם אחת, ואת התאריך רק אם הוא לא הפעם הקרובה ("הבאה: …"). `whenRecur` מכיר גם אות בלי גרש ("כל ד", "כל ב וד").
- צילומים: `docs/img/date-linear-week.png`, `docs/img/date-linear-month.png`.

## סבב 7 בדצמבר, בוקר – "הכל מה שממתין"
- **המרה חד־פעמית:** ב־`datesV2()` (בכל טעינה) – פעולה חוזרת על "ביום" בלי דדליין/ממתין → דדליין באותו יום (עבר – הפעם הבאה, `recurMove`), `event:"plan"` → `"deadline"`. `spawnRecurrence` בלי תאריך יוצר דדליין (לא "ביום").
- **הזמן הפנוי בתחנת היומן** (`rvFreeUI`, רק בסקירה המהירה – `calSoon`): השאלה "מתי אתה פנוי היום?" חלק מהתחנה, `c.draw` דלוק מראש, בלי כפתור הפעלה; "לא חובה: אפשר פשוט להמשיך". התור (`fill`) כמו קודם – עם סימון או בלי.
- **מורה ותלמיד לשפה החופשית** (`whenMap`/`whenEx`, הגדרה `whenLearn`: `{rows:[[ביטוי, תשובה יחסית, משקל]], ex}`): `whenNorm`, `whenRel` (תשובה יחסית: `k`, `off` ימים מהיום או `dow`+`wk` כשיש יום בשבוע/"שבוע", `t`, `recur`, `hide` – `{n,u}` או `{off}`, `w` ממתין), `whenFromRel`, `whenLearnGet`, `whenLearnPut`, `whenExFor` (דוגמאות ל־Claude). ב־`openDateLinear`: `freeRun` – נלמד ← מיד, בלי Claude; אחרת המקומי מיד ו־`whenClaude` מאחוריו: אם לא נגעו בחלון מאז (`freeTouched`) – מחליף ("✨ Claude דייק"), אחרת מציע ("✨ Claude קרא את זה אחרת – להחליף", `freeAlt`). `snap`/`restore`/`freeBase`. ב־`commit` – `whenLearnPut(ביטוי, מה שנשמר, תוקן?)`. הטבלה נשלחת גם ללוכד (`listsRows`, kind `when`: id = הביטוי, name = JSON של התשובה, area = משקל) – **הלוכד עוד לא קורא אותה**.
- **Claude במיון הדלי מחזיר גם חזרה ו"מופיע"** (`TEACH_RULES`, `teachClean` → `g.recur`/`g.hide`; חוזרת = דדליין; `sgTeachApply`).
- **ביטוי הזמן יוצא משם הפריט** (`whenStrip`): רק חזרה ("כל ד", "בכל חודש", "כל שבועיים") ו"מופיע…"; תאריך רגיל ("סוף היום", "מחר") נשאר. `sgGuess` → `g.clean`/`g.cleanFrom`, `sgApply` → `S.clean`, בכרטיס (`#triText`) מוצג השם הנקי, ו־`sortSave` מחליף כשהטקסט לא נערך. `whenRecur` מכיר גם "בכל" ("בכל חודש").
- **"סבב מעשי" בתפריט הציפור** (`openBirdPick`, אחרי שהסיור נראה) → `tourMind()`.

## "חוזרת" (7 בדצמבר)
- הסעיף "חוזרת" ב־`openDatePicker`: שבבי "כל כמה" (`freq`), שורת ימים `.dt-wd` שהיא הכלל עצמו (`daysOn`), "א'–ה'" (`.dt-wk`), שורת "הפעמים הקרובות" (`.dt-next`), ומקופל `rcMore` (`.dt-more`): מונה `.dt-step`, "מהיום שעשיתי", סוף. פירוט וסימולציה – `docs/round-recur.md`.

## מודל הנתונים
- **area**: `{name, hue:"a1".."a8", order, subs:[{id,name}], art?, artLib?, concepts?}`.
- **project**: `{name, area, areaAuto, kind, icon, iconBy ("auto"|"claude"|"lib"), outcome, order, sub, createdAt, concepts?, dates?, notPeople?}`; `dates:{plan?:{d}, deadline?:{d}}` רק ל־project (`projDates`, `setProjDates`, `openProjDates`). לפרויקט רק דדליין (`plan` ישן מוצג כ"מתוכנן", `PROJ_NAME`; הסקירה המהירה מציעה להמיר אותו). `notPeople:[personIds]` = "לא קשור" לאזכור.
- **action**: `{projects:[ids], ord:{id:n}, inbox, text, done, doneAt, createdAt, due?:{d,t?}, show?:"always"|"date", follow?:true, event, waiting, recur:{n,u,…}, slot?, idea, ref, milestone?, ms?:{d}, agenda?:personId, tags?:[..], notPeople?:[personIds], planWas?, dv2?, subs, note, art, artLib?, artConcepts?, teach?:{t,g,at}, todoistId, captureId, shot?, shotRead?}`
  - `plan` = **"ביום"** (KIND_NAME). `milestone:true` = אבן דרך (לא ב־`openActions`). `agenda` = נושא לדבר עליו עם אדם (בלי מכל, `inbox:false`). `dv2` = נערך אחרי 3 בדצמבר (לא מומר שוב). `teach` = התשובה של Claude למיון (`t` = הטקסט שעליו ענה; תקפה רק כש־`t===text`). `artLib` = האיור בא מהספרייה.
  - מכל = מזהה פרויקט או `"area:<id>"`. `inbox:true` = בדלי. `idea` = רעיון, `ref` = חומר עזר – לא נכנסים לשום רשימת עבודה (`openActions`).
  - צורות ישנות (`project`, `due/dueType/dueTime`, "מחכה"/`scheduled`, `schedWas`, `order`, `later`) מתוקנות פעם אחת בטעינה ב־`legacyCleanup()`; הקוד לא קורא אותן יותר.
  - קריאה דרך `actionsOf` (אינדקס `actIndex`, נבנה מחדש כש־`actVer` עולה – `actions` הוא `ActMap`). שינוי רק דרך `Actions.*`/`store.*`.
- **settings**: `focus`, `moments` (השגרות), `memory` (השלמה אוטומטית – כולל טקסטים של פריטים שנמחקו, נשאר בכוונה), `places`, `funnel`, `todoist`, `review` / `quickReview` (כולל `hist` – היסטוריית הצעדים), `reviewSkip`, `notDup` ({pairs}), `people` ({list:[{id,name,aliases,fullOnly?}]}), `nextOrder` ({ids} – הסדר שנגרר ב"הפעולות הבאות"), **`learn`** ({rows:[[מילה, מפתח, משקל]], ex:[{t,c}] – עד 10 תיקונים אחרונים, mark – זמן "סימון בדיקה"}), **`artlib`** ({items:[{k:"now"|"icon"|"area", c, w:[מילים], art, at}]}, עד 90). עזר: `saveSetting(k,data)` / `applySettingDocs` (בלי db – localStorage `gtd-set-<k>`).
- **localStorage (נוחות לדפדפן אחד):** `gtd-sort-recent`, `gtd-sort-last` (מיון), `gtd-next-filter`, `gtd-next-place`, `home-mode`, `rv-phone`, `gtd-learn-q` (שורות יומן שעוד לא נכתבו לגיליון).

## רכיבים משותפים (להשתמש בהם, לא לבנות מחדש)
`showDlg(d, focus)`, `openPop(cls, x, rect)` + `placeMenu`/`closeMenu`, `foldBtn(text, open, fn)`, `subRows(id, subs)`, `stepRow(id, s, kind, {drag:{sel,onDrop}}?)`, `cleanClaudeLine(text)`, `sureClick(btn, text, fn)` (מחיקה: לחיצה שנייה "בטוח? …" ואחריה `setUndo`), `setUndo({kind})` – סוגים: action, restore, **many** ({list:[{id,data}]}), project, fields ({id,data} – שדות קודמים), toIdea, toProject ({id:pid, act:{id,data}}), moment; `deleteProjectUndoable(pid)`, `isoDay`/`dayPlus`/`todayStr`, `svgIcon(name)` (כולל spark, check, chev, flag, person, eye, calendar, grid, tree, filter), `sparkMark()`, `holdDrag(row, sel, onDrop, {skip, onHold, onTrash})` (גרירה: לחיצה ארוכה ואז תזוזה; `onHold` = תפריט בלחיצה ארוכה בלי תזוזה; אין ידיות בשום מקום), `longPress(el, filter, fn)`, `areaMenu(a, x, rect, art, {inArea})`, `areaSort(list)`, `kbH()` (גובה המקלדת), `swapKeepingScroll` (חלונות). `render()` שומר גלילה ופוקוס כשנשארים באותו מסך. `.seg` = מתג מקטעים (role radiogroup). `.qs-line`/`.qs-cap`/`.qs-chips`/`.qs-chip` = שורות שבבים (מיון, סינון, סוג בחלון הפעולה). `sgDestPicker` = בורר "לאן" (חיפוש + אחרונים) – לשימוש חוזר. **גיליון:** `sheetsOk()` (מחובר ויש הרשאה – אף פעם לא שואל לבד), `sheetVals(r)`, `sheetTab(tab, fn)` (יוצר את הלשונית אם חסרה). **יומן:** `learnLog(type, text, [[field, local, claude, final, changed]])`, `logSoon(key, fn)` (רושם אחרי 10 שניות שקט).

## פניות ל־Claude (`sample` = `claude.use("sample")`; מעודכן ל־19:50)
- **אוטומטיות:**
  - `teachMany(items)` – **המורה במיון** (quick): פריט אחד בכרטיס המיון, או אצווה של עד 15 פריטים מהדלי (`teachBucketLater`); התשובה נשמרת על הפריט (`teach`). אותה פנייה גם ב־`sortSuggest` (התחום בהוספה המהירה). החליפה את `sortSuggest`/`suggestIds` במיון – פנייה אחת לכל מיון.
  - `drawNowArt` – איור "עכשיו" לפעולה בלי איור (**quick**; קודם מהספרייה, Claude רק כשאין).
  - `drawFor` → `askClaude` – פרויקט חדש: אייקון + תחום (**quick**; אייקון מהספרייה → פנייה קצרה לתחום בלבד, `{noIcon:true}`).
  - `drawAreaArt` – תחום חדש/שינוי שם (**quick**; קודם מהספרייה).
  - `readShot` – צילום שנכנס לדלי (תמונה, quick).
- **בלחיצה:** איור חדש (לחיצה ארוכה – תמיד Claude), `breakDown` ("פירוק לצעדים", default), `suggest` (מצב רצוי/פעולות לפרויקט, quick), הצעת תגיות ב־`tagEditor` (quick), `suggestIds` בשינוי שיוך (`renderAssign`, quick, רק כשיש >3), `distinguishDup` ("זה לא אותו דבר", quick).
- חוץ מזה `mcpNs.callTool` (יומן, Todoist, הגיליון, מיקום) – קונקטורים, לא מודל. הערכת צריכה (19:15, לפני המעבר ל־quick): ~55 אלף טוקנים ליום בשימוש רגיל, רובה מהאיורים.

## סבב 6 בדצמבר, לילה – תזמון במיון ובשפה חופשית
- **כרטיס המיון** (`sortCard`): כשאין עדיין תאריך – כפתור שקט "תזמון" (`.sg-sched`, `dateChip` עם `o.label`) בסוף המשפט, לכל סוג חוץ מרעיון/חומר עזר/אירוע/עשיתי. אותו כרטיס בטלפון, בדלי במחשב (`.dr-sg`) ובשלב הדלי בסקירה.
- **מיון מפורט** (`buildSortPanel`): שורה "מתי" עם אותו `dateChip` לפעולה, פריט ברשימה, ממתין ופרויקט (בפרויקט – דדליין בלבד).
- **שפה חופשית בחלון התאריכים** (`openDatePicker`): שדה "מתי?" בראש החלון – בכל מקום שהחלון נפתח (גם בחלון הפעולה). Enter = מילוי החלון, Enter שוב = שמירה. `draft.focusFree` = פוקוס על השדה (רק במחשב, `isDesk()`).
  - `whenParse(text)` (מקומי, אחרי `sgDate`): משפטים מופרדים בפסיק או ב־"ו" לפני מילת מפתח. "עד …" = דדליין; "להסתיר עד …"/"לא לפני …"/"שבוע לפני" = `hide`; "לבדוק/מעקב/ממתין (ל/מ־שם) …" = ממתין (בלי תאריך – בעוד שבוע); "כל יום/שבועיים/שני ורביעי/ימי חול/סוף כל חודש" = `recur`; אחרת – "ביום". תאריכים: `whenDate` (חודשים בעברית, "סוף החודש/השבוע", "יום ה'", "ב־25", ואז `sgDate`). שעה: `whenTime` ("בשעה 10", "14:30", "ב־10" ליד יום, "בערב"; 1–6 = אחה"צ).
  - `whenClaude(text)` – כשהמקומי לא הבין ויש Claude: `sample.json` quick, אותה צורה. ✨ בהודעה כשזה מ־Claude.
- **7 בדצמבר:** בכרטיס המיון, עריכת התחום והאדם לא מוסתרות עוד מאחורי "+ עוד רשימה" (פריט ברשימה). פריט ברשימה מקבל תזמון כמו פעולה (נבדק עד השמירה).
- **מקלדת במחשב:** D בדלי פותח את הכרטיס ואת התזמון (במקום T שהוצע).

## סבב 7 בדצמבר – גרסת המחשב, שכבה 3; קיצורי הלוכד
- **הסקירה במעטפת:** `desk2 = () => isDesk()` (גם בזמן הסקירה). `rvPlace` קורא קודם ל־`rvPlace2(k)` (המקומות בדפי המעטפת; `rvRow2`, `rvPage2`), `rvBackPlace` – ענף משלו; `rvGoScreen` במעטפת מחליף רק hash (בלי `dlg`/`birdDlg`). ב־`rvTick`: `W` = רוחב המרכז (בלי הסרגל), השחף על `rvNavAt(scr)`, הבועה במרכז התחתית. בלוק "the review in the computer's shell" לפני `rvGoScreen`. פירוט – `docs/desktop-v2.md`.
- **מבט על:** `homeIsMap` – תמיד מפה במחשב; הכותרת "מבט על"; `#homeTog`/`#peopleBtn` מוסתרים במעטפת.
- **רעיונות בדף תחום:** קיפול בסוף `renderDeskArea` (`ideaRow(it, areaKey)`, `ideaForm(ak,"dkaIdea")`).
- **הדבקה/גרירה לדלי:** `bucketAny` (כל דף במעטפת, לא בזמן הקלדה), `bucketNav` (גרירה אל "דלי" בסרגל), `dropMark`.
- **הלוכד:** `ShortcutPickActivity` + `activity-alias` ‏`.ShortcutAdd`/`.ShortcutDictate`/`.ShortcutShot` עם `CREATE_SHORTCUT` – מופיעים ברשימת "קיצורי דרך" של אפליקציות אחרות (Button Mapper).

## סבב 6 בדצמבר, 21:33 (גרסה `1796585621-d2cc`)
- **"לעבוד על זה עם Claude" – הודעה מוכנה לשליחה:** `claudeBrief(id)` = ההודעה המקומית: בקשה אחת לפי הפועל (`cwVerb`/`CW_VERBS` → `CW_ASK`: write · talk · find · buy · decide · plan · ברירת מחדל = הצעד הראשון), "לדבר עם" (agenda) → נקודות לשיחה, ממתין → תזכורת מנומסת; ושורות הקשר רק כשהן משנות: פרויקט + תוצאה, דדליין/"ביום", הערה (400 תווים), תת־פעולות פתוחות. `claudeFacts(id)` = כל הפרטים (ההודעה הארוכה הישנה) – חומר הגלם ל־Claude.
- **בפרויקט:** `projectBrief(pid)` לפי המצב: רשימה → לסדר; אין פעולות → 3 פעולות הבאות אפשריות; דדליין בתוך 21 יום → תוכנית יומית; 6+ פתוחות → 3 החשובות; אחרת → ההודעה של הפעולה הבאה. `projectFacts(pid)`. הקישור: ב־`projFoot` (שער הפרויקט בטלפון ודף הפרויקט במחשב) וב־`renderPP` (`.pp-cw`, בשורת התאריכים).
- **החלונית:** `cwPop(draft, facts, ev)` – `openPop("pop cw-pop")`, תיבת טקסט (אפשר לערוך), "לפתוח ב־Claude ↗" (`cwOpen`: לשונית `claude.ai/new?q=` + העתקה ללוח) ו"העתקה". המקומי מיד; `cwRefine` (quick, JSON `{msg}`) מחליף אם לא נגעו בטקסט, "✨ נוסח עם Claude". מטמון בזיכרון בלבד (`cwCache`, לפי `facts`) – לא נשמר בנתונים. `workWithClaude(id, ev)`, `workOnProject(pid, ev)`.
- **חלונית פתוחה שורדת ציור מחדש:** `swapKeepingScroll` ו־`renderPP` משאירים את `pop` אם הוא בתוך החלון.
- **הסיור:** תחנה 2 = "עקרונות היסוד" (לכידה, הבהרה, ארגון, סקירה, עשייה + פעולה הבאה ותוצאה); `TOUR_N=14`. **תיקון:** בטלפון כלל השורה האחת של כותרת הסקירה (`.rvb:not(.say-full) .rv-say`) כיווץ וחתך את כותרת התחנה – `.rvb-body>*{flex-shrink:0}` ו־`.tour-bub .rv-say` בשורות רגילות.

## סבב 3 בדצמבר, 19:50 – מורה ותלמיד (גרסה `1796320227-a589`; הלוכד commit `b80a59c`)
- **שני באגים בכרטיס:** `.sg-sent .qa-date{max-width:100%;flex:0 1 auto}` + `.qa-name` עם `white-space:normal`. `sortFollowDate(S, nk)`: מעבר למעקב מעביר את "ביום" (או דדליין שנוחש) לתאריך המעקב, ורק בלי תאריך – בעוד שבוע (`S.followAuto`); יציאה ממעקב לפעולה/פריט – תאריך מעקב שלא נוצר לבד הופך ל"ביום".
- **המורה:** `TEACH_RULES` + `teachContext()` (תחומים, עד 220 פרויקטים, אנשים עם כינויים, 8 תיקונים אחרונים מ־`learnEx`, התאריך והיום בשבוע) → JSON `{kind, dest, area, person|newPerson, date:{k,d}, newProject, keys}`; `teachClean` בודק מזהים (`sgDestOk`, `areaById`, people). `teachOf(a)` = התשובה השמורה כשהטקסט לא השתנה. `teachBusy`/`teachTried` – בלי לולאות. כרטיס המיון: המקומי מיד (`sgApply` – שומר `S.src.l` ו־`S.shown`), ו־`sgTeachApply(S,c)` ממלא רק שדות שלא השתנו מאז ההצעה האחרונה (השוואת `sgFieldsOf(S)` ל־`S.shown`); ✨ על מה שמילא. `sgFor(a)` (שורת ההצעה בדלי והחלקה) = המקומי + `teach` השמור.
- **התלמיד:** `learnMap` (מילה → מפתח → משקל), מפתחות `d:<מכל>` · `a:<תחום>` · `k:<סוג, כולל agenda>` · `p:<אדם>` · `t:<תגית>`. `learnWords(text, keys, strong)` – מילה מ־`keys` של Claude: משקל 1, אחרת 0.35 (בלי keys של Claude: 0.6); אדם רק ממילים ש־Claude סימן. `learnScores(text)`, `learnLead(list, ok)` (מוביל ברור: ≥1.2 ופי 1.8 מהשני). `learnKeyOk` – מפתח של פרויקט/אדם/תחום שנמחק לא נספר ונמחק בשמירה. `learnSave` (3 שניות אחרי; מעל 3000 שורות – 1800 המילים החזקות) → `settings.learn` + לשונית `Learn` (`learnSheetLater`, 20 שניות) + `pushLists`. ב־`sgGuess`: סוג נלמד רק כשאף כלל לא דיבר; אדם נלמד במעקב/לדבר עם; "לאן" נלמד לפני `sgProject`; תחום נלמד לפני `localSuggest`.
- **מאיפה לומדים:** `sortSave(S,t,id,how)` עוטף את `sortSaveCore` וקורא ל־`sgLearnSort` – כל מיון שאושר. שדה ש־מתיתיה שינה (סופי ≠ מה שהוצג) – משקל כפול, ונכנס ל־`learnEx`. הוספה מהירה וכמה יחד לומדים אבל לא נרשמים ביומן.
- **יומן האמינות:** `learnLog` → תור `logQ` (localStorage `gtd-learn-q`) → `logFlush` ללשונית `Log` בגיליון הלוכד: time | type (sort/tags/area/art) | text | field (kind/dest/area/who/date/tags/area_p/art) | local | claude (`-` = לא נשאל) | final | changed. הזמן מקומי (`localStamp`).
- **מסך "אמינות"** (`openReliability`, `#relDlg`): קישור שקט "אמינות המיון" מתחת לטופס "גיליון הלוכד" בדלי. אחוז המקומי לכל שדה מול Claude, מיון שלם נכון, עמודות לפי שבועות, 8 הטעויות הנפוצות, שורת איורים. "סימון בדיקה" (`sureClick`) מאפס.
- **תגיות:** `tagLocal(text, have)` – עד 3 שבבים מקווקווים (`.tag-chip.sug`); לחיצה מוסיפה (משקל 1). תגית שהוקלדה – משקל 2. כפתור Claude: אחרי 10 שניות (`logSoon`) תגיות של Claude שנשארו נלמדות.
- **תחום פרויקט חדש:** `addProject` – תחום שנבחר מלמד (`a:` ×2); בלי בחירה – `learnArea(name)` לפני `guessArea`; Claude קובע ב־`drawFor` ונרשם ביומן (`area_p`).
- **ספריית איורים:** `artLib` (`settings.artlib`) + איורים קיימים (`artLibAll`). `artFind(kind, text, avoid)` – חפיפת מילים (≥3 אותיות, ציון ≥4), בלי אותו איור כמו שכנים. `artAdd` אחרי כל ציור של Claude. איור מהספרייה מסומן (`artLib`/`iconBy:"lib"`); "איור חדש" אחריו = "miss" ביומן.
- **ללוכד:** `listsRows` מוסיף עד 500 שורות חזקות: `[מילה, "learn", מפתח, משקל, ""]`. `Guess.guess(..., learn = Lists.learn(ctx))`. הלוכד לא פונה ל־Claude.

## סבב 3 בדצמבר, 18:25 – מיון מהיר (גרסה `1796314982-75aa`; הלוכד commit `6cdeb41`)
- **ניחוש מקומי (בלי AI):** `sgGuess(text)` → `{kind, dest, area, person, personName, date:{k,d}, newSug, keys}`. `SG_STOP`, `SG_VERB`, `SG_FOLLOW`, `sgDate` (תאריכים d.m, "עד ה־15", "(ב)עוד N ימים/שבוע/שבועיים/חודש", מחר/מחרתיים/היום/שבוע הבא/חודש הבא, "ביום שני"; `by` = "עד" לפניו), `sgProject` (`sgVariants`/`sgStrip`), `sgTopic` (אחרי בנוגע ל/לגבי/בעניין/בקשר ל/בנושא → `newSug`). kind "agenda" = פעולה עם אדם. `sgApply(S,g)` (`S.auto` = Set של מה שנוחש, `S.newSug`), `sgFor(a)`.
- **כרטיס ההצעה** (`renderSortItem`): `sortCard(card, S, {repaint, save, del})` – משפט `.sg-sent` של `.sg-pill` (kind / dest / area / who) + `dateChip`; `.auto` (מקווקו + ✨), `.need`; `S.edit` פותח `.sg-edit` במקום. `.sg-offer` "פרויקט חדש: …?". `.sg-ok` "✓ אישור" (אירוע → "✓ ליומן"). `sgSetKind(S,k)`, `sgDestOk`, `sgDestLabel`, `sgKindLabel`, `sgNeedsDest`, `sgAgenda`, `sgSentence`. `S.touched` – אחרי בחירה ידנית שינוי טקסט לא מנחש מחדש. "▾ מיון מפורט" (`S.full`) = `buildSortPanel` הישן על אותו `S`.
- **"לאן" אחד:** `sgDestPicker(S, done, {noNew})` – חיפוש + `.sg-prow`; בלי חיפוש: הנוכחי, `sortRecent()`, ואז מאותו תחום (8); "+ פרויקט חדש: <q>".
- **מהירות:** `.sg-quick`: "✓ עשיתי" · "כמו הקודם · X" (`sortLast`/`sortFromLast`/`sortLastLabel`; `sortRemember(S)`) · "למחוק". אחרי שמירה – `setUndo({kind:"restore"})`.
- **"לא בטוח?":** `S.q` + `ALLEN` (q1–q4) + `allenBox` → `sgSetKind`.
- **הדלי:** שורת `.bk-sug`; `bkSwipe(row,id)` – ימינה > 90px `bkAccept`, שמאלה `bkDelete`; **בחירה של כמה:** `bkSel` (Set), `.bk-tools`, `.bk-bar` → `renderMulti`.
- **ללוכד:** `listsRows` מוסיף אנשים. `addFromHint`: `kind:"done"` בלי תחום → נרשם כבוצע בלי מכל.
- **הלוכד:** `Guess.kt`, `SortState` (`chooseKind` – לא `setKind`), `SortMemory` (prefs `funnel_sort`), `SortPanel`, `CaptureSheet`.

## סבב 3 בדצמבר, 17:50 (גרסה `1796312896-99c4`)
- **סוג בחלון הפעולה:** `adKindBox(id,a)` (`AD_KINDS` = פעולה · מעקב · פריט ברשימה · פרויקט · רעיון · חומר עזר); `adMore`; "פרויקט" → `actionToProject(id, areaId)`; ביטול `toProject`/`fields`.
- **"מעקב" במיון:** `SORT_KINDS` כולל `follow`; `sortFollowDate`, `sortWho`, `sortComplete`; `addFromHint` מקבל `kind:"follow"`.
- **"הפעולות הבאות"** (`renderNext`): `nextBar()`, `nextFilterPanel()` (`nfOpen`, `NF_DATES`, `tagFilter`), מצב `nf` (`NF0`, `nfOk`, `nfActive`, `nfSummary`); גרירה בתוך תחום → `saveNextOrder`/`nextOrder`.

## סבב 3 בדצמבר, 14:35 (גרסה `1796301319-2c78`)
- **"חזרה" בסקירה = היסטוריה:** `review.hist` (עד 80), `rvPush`, `rvGo(step, auto)`, `rvBack()`, `rvBackTo`, `rvBackOut(k)` → `rvBackUI`, `rvBackPlace`, `rvPres`.
- **"עכשיו" מהסקירה:** `rvLate(a)`, `rvToNow(id, key)`, `rvPark`, `nowPin`, `.now-perch`, `.now-rvask`, `rvFromNow`.
- **שלב התאריכים, פרויקט:** שם הפרויקט (`.rv-ev`); דדליין קרוב/שעבר/`plan` ישן – שאלות מתאימות.

## מסך הפרויקטים, 3 בדצמבר 10:05 (גרסה `1796285109-dce9`)
- **"הכל":** `#birdBtn` = "הכל"; "ממעוף הציפור" נשאר רק בסקירה.
- **כותרת:** `.ttl` מתכווץ; `#summary` מציג רק `statusNote`.
- **"עריכה" ירד:** `#editAreas` רק בזמן עריכה ("סיום"); כניסה דרך `areaMenu` בלחיצה ארוכה.
- **מתג אריחים/מפה:** `#homeTog` (`homeCanMap()`).
- **כתמים:** גודל לפי מספר הפרויקטים, מינימום 4.5%.
- **אייקון:** `iconEl` – בלי אייקון → `.ic.dot`.
- **סדר בתחום:** `areaSort`: תקוע → פרויקט → שוטף → רשימה.

## סבב 3 בדצמבר (מה נוסף ואיפה)
- **השלמה אוטומטית:** `input.dataset.mem="1"`; `memMatches`, `memShow/memHide`, `.mem-box`.
- **תאריכים:** דדליין · ביום · מעקב (`ACT_KINDS`). `dayBound`, `dayOf`, `offDay`, `dayMissed`. `hideObj` (`{d}` או `{n,u}`), `hideUntil`. `datesV2()`. חלון התאריכים: אקורדיון (`openK`, `.dt-sum`), `showPicker()`.
- **חונה:** `eyeMark`, `waitTitle`, `parkCard`.
- **חלון פרויקט:** `dlgNextId`; אבני דרך (`milestonesOf`, `milestoneRow`, `openMilestone`, `msSoon`); `projFoot`; `projectToIdea(pid)`.
- **שיוך:** בחירה יחידה ב־`renderAssign` (`tri.back`).
- **כפילויות:** `normTxt`, `sameText`, `findDup`, `dupLine`, `attachDup`; שלב `dups` בשבועית (`rvDupList`, `mergeDup`, `distinguishDup`).
- **תגיות:** `tagsOf`, `allTags`, `tagEditor`, `tagFilter`/`tagOk`, `tagFilterRow`.
- **אנשים:** `people`, `ensurePerson`, `personByName`, `personIn`, `agendaOf`, `waitingOn`, `peopleRow`, `openPerson`, `addAgenda`; `calEv.who`.
- **מפה במחשב:** `renderHomeMap` (`homeIsMap`, `homeCanMap`, `homeMode`, `blobShape`), `fitReg(reg,k0)`.
- **סקירה בטלפון:** `rvPhoneTry()` (localStorage `rv-phone`), `.say-full`, `rvWeekPaint` narrow.

## סבב 3 בדצמבר בבוקר (גרסה `1796282289-d4b0`)
- **אזכורי אנשים:** `MENTION_PFX`, `personKeys(p)` (`p.fullOnly`), `mentions(p, text)`, `mentionedIn(p)`, `mentionedProjects(p)` – מחושב בתצוגה, לא נשמר.
- **אבני דרך:** `.ms-plus`; `milestoneRow`: `.ms-line` = `.ms-wire` + `.ms-bead`; `.ready` + "✓?".

## סבב 3 בדצמבר, 09:40 (גרסה `1796283518-4c0a`)
- **גרירה:** `holdDrag` במקום כל הידיות; `.lifted`; לחיצה ארוכה בשורת פעולה = `openActionMenu`, ממשיכים לזוז = גרירה. `armLaterDrag`.
- **אבני דרך שהושגו נשארות:** `msAllOf(pid)`; `.ms-done` + `.ms-ok`.
- **חלון הפעולה** (`renderActDlg`): כותרת → `.ad-sub` → `#adNote` → תאריכים → תגיות → תת־פעולות → סוג → "נוצרה ב…" → "סימון כבוצע" | "העברה" + "מחיקה".
- **מקלדת:** `kbH()`, `kbGuess`, `kbApply` → `--kb`; `dialog{bottom:var(--kb)}`. לא להשתמש ב־transform/translate על dialog.

## השחף (3 בדצמבר, 10:37)
- `GULL_L` + `GULL_T` (`rotate(-20 21.6 14.2) scale(1 .85) translate(0 2.5)`); כנף שנייה = `translate(43.2 0) scale(-1 1)`; גוף `ellipse 21.6,15 r 2.7×3.1`. `gullInner()`, `GULL_VB` (`-3.14 -12.11 49.48 49.48`). `birdSvg()`, `reviewBirdSvg()` (`.gull`, `g.w1`, `g.w2`).
- מעוף: גלישה (`rvGlideL/R`); תנועה (`rvBeatL/R`, 1.05s) עם `rvBob`; נחיתה ±16°.
- אייקון הלוכד: `drawable/ic_home_fg.xml` על `ic_home_bg` (commit `4e4d265`).

## הסיור באפליקציה והסבב המעשי (6 בדצמבר)
- **הסיור** (מומש בשיחה ב־claude.ai, גרסה `1796587397-a1cb`; מסמך הסבב לא הועתק): `TOUR` (14 תחנות), `openTour`, `tourGo`, `tourPaint`, `tourPlace`, `tourClose`, `tourOffer` (מוצע ונפתח לבד למשתמש חדש), התקדמות ב־localStorage `gtd-tour` (`tourSaved`/`tourSave`). השכבה: `tourLayer` (זרקור `tourSpot`, שחף `tourBird`, בועה `tourBub`).
- **הסבב המעשי** (22:11): משתמש חדש בלי פרויקטים שמסיים את הסיור ("לרוקן את הראש") → `tourMind()` מדליק `tourPrac={sorted, gate, more}` ופותח את הסקירה השבועית בתחנת `mind`.
  1. **ריקון ראש** – הסקירה עצמה, עם טקסט משלה ("סבב מעשי · 1 מתוך 3"); בלי שורה אחת לפחות לא ממשיכים.
  2. **הדלי** – לפני הפתיחה האוטומטית (`rvInboxAuto`) הסבר ו"להתחיל" (`gate`); כל פריט שיוצא מהדלי מעלה את `sorted`; אחרי `PRAC_N`=2 (או דלי ריק): "להמשיך למיין" (`more`) או "ל״עכשיו״" (`pracNow`). "לדלג על הדלי" – גם ל־`pracNow`.
  3. **עכשיו** – `pracNow` מאפס את הסקירה השבועית (לא נשארת סקירה חצי גמורה) ועובר למסך עכשיו; `pracShow("now")` – בועת הסיור עם זרקור על `.now-card`/`.dk-focus` ו"לבחור פעולה" (`pracPick` → `openPick("main")`); אחרי בחירה `pracShow("go")` – "יוצאים לדרך"; `pracEnd` שומר `prac` ב־`gtd-tour`. בלי פעולה פתוחה – בועה שמסבירה, ו"סיום".
  - בזמן הסבב: בלי פס התחנות של הסקירה, בלי שם החלק, בלי שורות הפתיחה של התחנות ובלי "חזרה". "×" (`rvPause`) מבטל את הסבב.

## תצוגות
- **כותרת עליונה:** שם המסך (+ `#homeTog`), "הכל", "סיום" (רק בעריכה), ציפור (`#qrBtn`) = סקירה, פלוס = הוספה מהירה.
- **עכשיו** (`renderNow`): פעולה אחת גדולה, "אחר כך", האירוע הבא, כרטיס הסקירה השבועית. חלון הבחירה (`openPick`).
- **הפעולות הבאות** (`renderNext`), **דלי** (`renderInbox`), **פרויקטים** (אריחים או מפה), **תחום** (`renderArea`, `refClip`).
- **חלון פרויקט** (`renderDialog`); בשוטף (`byDay`): היום / מחר / "שאר הפעולות".
- **"חונה אצל מישהו אחר"** (`parkCtl`, `applyPark`, `projWaiting`, `followParked`, `waitingLabel`).
- **הוספה מהירה** (`openSheet`/`buildSheet`): שורת טקסט, `dateChip`, "למיין עכשיו". לא ממוין = לדלי; ממוין = `sortSave`; חסר = לדלי + `openTriage(id, {seed})`.
- **מיון פריט מהדלי:** `openTriage(id)` → `renderSortItem`; הלוח הישן `buildSortPanel(panel, S, getText, repaint, {onEvent})` (`SORT0()`, `sortComplete`, `sortSave`).
- **שינוי שיוך** (`openTriage(id, {mode:"assign"})` → `renderAssign`). **כמה יחד** (`tri.mode="multi"` → `renderMulti`).
- **הלוכד ↔ הדף:** `pushLists` כותב ללשונית `Lists`; `addFromHint` מקבל `{area, kind, cont?, newProject?, first?, dates?, waiting?}`.
- **"הכל"** (`renderBird`, `renderBirdMap`), **מסכי הסקירה** (`rvScreen` "page"/"cal").

## כללי תאריכים (ישן – ראו "תאריכים כמו בטודואיסט")
- דדליין, ביום, מעקב. דדליין מכניס לרשימה תמיד; "ביום" רק באותו יום; מעקב מוציא עד היום הנקוב. "הסתר עד…" – תאריך משלו או יחסי לדדליין. ב"הפעולות הבאות": בפרויקט הפעולה הבאה; מכל פרויקט/שוטף/רשימה כל פריט עם דדליין, או "ביום" של היום (לא מוסתר); מעקב בלבד – מהיום הנקוב.
- תאריך פרויקט עוד לא משפיע על "הפעולות הבאות" ועל השבועית (לא הוחלט); במהירה כן.

## הסיור באפליקציה (6 בדצמבר)
- `TOUR` (13 תחנות, `TOUR_N`) בסוף הסקריפט: `{t, h (המסך), spot() (הזרקור), say:[פסקאות], ex?:[דוגמאות], note?}`. `openTour`, `tourGo`, `tourPaint`, `tourPlace`, `tourClose`; שכבה `#tourLayer`, בועה `.tour-bub`, דוגמאות `.tour-ex`. נפתח מתפריט הציפור ("סיור באפליקציה"), ומוצע במסך עכשיו למשתמש חדש (`tourOffer`). המצב ב־localStorage `gtd-tour` (step/done/no).

## הסקירות
- `rvMode` weekly/quick, `RV_WEEKLY`/`RV_QUICK`, `rvGroups`. השבועית: פתיחה → ריקון ראש → דלי → יומן אחורה → יומן קדימה → פרויקטים → פעולות → רעיונות → פוקוס (כפילויות לפני הפרויקטים, רק כשיש). המהירה – שונתה ב־6 בדצמבר, ראו `docs/pending.md`.
- שכבה `#rvLayer`: לוחות חסימה, זרקור, ציפור, בועה. הבועה צמודה לתחתית; `body.rv-pad` + `rvScrollFit`. "להתחיל מחדש" (`rvResumed`). "חזרה" – לפי `review.hist`.
- הדלי בסקירה פותח כל פריט בכרטיס ההצעה (`openTriage`, `rvInboxAuto`). `rvSure` = דפוס "בטוח? …".

## עקרונות שהוחלטו
- פרויקט לפי GTD: כל דבר שדורש יותר מפעולה אחת. רעיונות הם רק רעיונות. חומר עזר רק לעיון.
- המונח הוא "פעולה/פעולות", אף פעם לא "משימה/משימות".
- ממשק בעברית, RTL, Assistant ו־Fredoka, צבעי תחום a1–a8, איורים שטוחים.
- הסקירה היא סיור במסכים האמיתיים; בועה נקייה; שום חלון צף מעל מסך אחר.
- מעקב ברמת פעולה (מ־6 בדצמבר נקרא "ממתין"). ה־tickler הוא "הסתר עד…".
- מיקום: רק כשהלוכד פתוח, בלי מעקב ברקע ובלי geofencing.
- מסך הפרויקטים: ידידותי ונקי – בלי ספירות ובלי התראות.
- מחיקה בכל מקום: לחיצה שנייה באותו כפתור + ביטול. כל דבר שמוסר מהאפליקציה נשמר עם הקוד שלו בגנזך (`claude/archive*.md` במסמכי הפרויקט; מעכשיו – גם בהיסטוריית git).
- מיון: רוב הפריטים בלחיצה אחת; הצעה אף פעם לא נשמרת בלי לחיצה; פרויקט חדש רק מוצע.
- **מורה ותלמיד:** המקומי מיד, Claude קובע (רק במה שלא נגעו בו); התשובה הנכונה = מה שמתיתיה אישר; לומדים רק ממה שאושר. המטרה לטווח ארוך: גרסה סופית (Google Play) שעובדת אופליין בלי מנוע AI. הלוכד לא פונה ל־Claude.

## דרך עבודה מועדפת
- בקשות לשינויים לא מממשים מיד: רושמים ב־`docs/pending.md`, ומממשים יחד כשמצטברים או כשמתיתיה מבקש.
- הכי חסכוני: לרשום רעיונות בשיחה קלה, ולפתוח שיחה חדשה ונקייה לכל סבב מימוש.
- לענות למתיתיה בעברית. מה שקלוד הוסיף מעצמו מסומן **[הצעה – לאשר עם מתיתיה]**.

- **הוספה מהירה (6 בדצמבר):** `buildSheet` – כפתור "לדלי"/"לשמור" (`.qa-go`) לצד האיור; בשליחה הטקסט עף אל האיור עם `rvThrow(inp, text, send, "qa-fly")` (אותה פונקציה של ריקון הראש בסקירה).

## סבב 7 בדצמבר, צהריים – הרשימה של יואב
- **חלון התאריך – פענוח תוך כדי הקלדה** (`openDateLinear`): החלק העליון קבוע – `shell` עם `res` (המשפט), טופס `ff` עם השדה `fi` ו־`fmsg` (`drawMsg`: הודעה ו"✨ Claude קרא את זה אחרת"). `paint()` מצייר מחדש רק את `body` (`.dt-body`, `display:contents`), ולכן השדה לא מאבד פוקוס.
  - `liveRead(v)` רץ 350ms אחרי הקלדה, עם המילון (`whenLearnGet`) או הקורא המקומי (`whenParse`) בלבד.
  - `askLater(v)` רץ אחרי 1.1 שניות: Claude בודק מאחורי התלמיד, או קורא ביטוי שאף אחד לא הבין.
  - `liveBase()`: אם המשתמש נגע בבחירות מאז הפענוח האחרון, המצב הנוכחי הוא הבסיס; אחרת – חוזרים לבסיס ומפענחים מחדש.
  - Enter: ביטוי שנקרא – נשמר מיד (גם לפני שהדיבאונס רץ); ביטוי ש־Claude צריך לקרוא – Enter שני.
  - שעה שנקראה מדליקה "ביומן" (`evKey=K`, נשמר גם ב־`snap`/`restore`).
- **"ביום" = דדליין + מופיע רק ביום עצמו:**
  - `onDayHide(h)` / `onDayOf(a)`. תצוגה: `sentence()` בחלון ("ביום ג׳" בלי "יופיע רק ביום עצמו"), `recurWhen(r,k,h)`, `sgDateText`, `entryLabel`.
  - `dayBound`/`dayOf` כוללים אותו, וגם `showsByDate`: מופיע ביום שלו בלבד. כשהיום עבר – `dayMissed` והשאלה בסקירה המהירה (`setDay` שם מזיז את ה־deadline, ו"בלי תאריך" מוריד גם את ה־hide). חוזרת כזאת לא נחנית אחרי היום שלה.
- **מיון:**
  - אין ניחוש תחום מ"האחרון שמוין".
  - "+ פרויקט חדש…" ראשון תמיד ב־`sgDestPicker` (בלי טקסט – מבקש שם). פרויקט חדש פותח `S.edit="area"`.
  - "nx" (הבאה/בהמשך) אחרי "dest" ב־`sgParts`.
  - בסבב המעשי – `.tri-prac` מעל הכרטיס (`renderTriage`).
- **מחשב:** "העברה לתחום…" ב־`renderDeskProject` (`openMenu(...,"move")`); קליק בשורת דלי פותח (`dkBucketRow`); "עכשיו" במקום "היום"; `.dr-sg .sg-who .btn` מוסתר; `.dr-sg .sg-pill>.spark{order:2}`.
- **טלפון:** `inboxTabCount()` (נקרא מ־`render`) – מונה `.tab-n` בלשונית "דלי"; ההוספה המהירה נפתחת שוב אחרי מיון שנפתח ממנה; "לאן?" מתמקד רק ב־`isDesk()`.
- **אחר:** `focusNow` מדלג על ממתין עתידי; `reviewDue` לפני הסקירה הראשונה = שבוע מ־`firstUse()`; `pracNow` סוגר כרטיס מיון ומאפס את `rvInbox`.
- **סיור קצר או מקיף** (בהמשך אותו יום): תחנת הפתיחה (`TOUR[0]`) משותפת לשני הסיורים, ובה שני כפתורים – "סיור קצר · 5" (ראשי) ו"סיור מקיף · 14". `TOUR_SHORT` כולל את תחנת הפתיחה ועוד 4 תחנות: איך זה עובד, הדלי, עכשיו, הסקירות. `tourMode` ("short"/"full") ו־`tourList()` מחליפים את `TOUR` ב־`tourGo`/`tourPaint`/`tourPlace`/החצים. המצב נשמר ב־`gtd-tour` (`mode`; בסיום גם `short`/`full`). בפתיחה מחדש באמצע – ממשיכים באותו סיור; פתיחה רגילה – מתחנת הפתיחה, עם הבחירה. בתחנת הפתיחה פס התחנות מוסתר. בסוף הקצר: "המקיף – בתפריט הציפור". תחנת התאריכים בסיור המקיף עודכנה לחלון הלינארי.

## חבילה ב"עכשיו" (7 בדצמבר)
- בחלון "מה עושים עכשיו?" (`openPick("main")`) שורה "חבילה" (`.pick-bundle`): שבב לכל תגית שיש לה פעולות פתוחות, עם המספר. בחירה = `focus.bundle` (נשמר ב־`settings.focus`); הפעולה הנוכחית עוברת ל"אחר כך".
- `focusOk` (מה שהיה `ok` בתוך `focusNow`), `bundleOk`, `bundleList(tag)` (לפי תאריך, אחר כך לפי יצירה), `bundleNext(tag)`. ב־`focusNow`: כשאין עיקרית ויש חבילה – הבאה בחבילה, לפני "אחר כך".
- בכרטיס: `.now-bundle` – "#תגית · עוד N" / "האחרונה" + "סיום החבילה". חבילה שנגמרה מתנקה לבד; בחירה ידנית של פעולה, או "הסר", מסיימות אותה.

## פירוק אוטומטי בדלי (7 בדצמבר)
מתיתיה: "כשאני מזין לדלי, למשל בהקלטה, תפרק את זה אוטומטית לפריטים נפרדים". בשיטת מורה ותלמיד. הקוד – בבלוק "Splitting what comes into the bucket", אחרי `teachBucketLater`.
- **מה מפוצל:** רק פריט שנוסף לדלי **במכשיר הזה** (`splitMine`): `Actions.add(null, t)` (שורת הדלי, הוספה מהירה, הדבקה, ריקון הראש) ו־`addFromHint` בלי רמז (ייבוא מהלוכד). כך שני מכשירים לא מפצלים את אותו פריט. לא מפוצל: הוספה מהירה עם "למיין עכשיו" שנפתחת ישר למיון (`{noSplit}`), צילומים, פריט שכבר נבדק (`a.sp`).
- **התלמיד** (`splitLocal(text)` → `{parts, cuts, cand}`): חותך במילות חיבור (`SPLIT_BASE` – "וגם", "חוץ מזה", "בנוסף", "ואחר כך", "ועוד דבר", "ולא לשכוח"…, נקודה, `;`), בפסיק רק כששני הצדדים מתחילים בפועל ("לשלוח מייל לדני, להזמין תור"; לא "חלב, ביצים"), ו־"ו"+פועל (`ו+`) רק אחרי למידה. צד שמאל ≥2 מילים; צד ימין – פועל (`splitVerb`) או ≥2 מילים ("לקנות חלב וגם ביצים" נשאר אחד). כל חלק מנוקה (`splitClean`: "אני צריך", "גם", פיסוק בסוף). פחות מ־4 מילים – לא נוגעים. כדי לחתוך צריך משקל ≥1: בסיס + נלמד (`splitW`).
- **המורה** (`splitClaude(g)`, quick, JSON `{items, cuts}` + עד 8 תיקונים אחרונים): נשאל כשהתלמיד חתך, ראה מקום לחתוך, או כשיש ≥6 מילים. הלמידה: חיבור ש־Claude חתך בו – 0.25+; חיבור שהתלמיד חתך (או ראה) ו־Claude לא – 0.25−. אם אף חלק לא נגעו בו (`splitFree`: הכל בדלי, הטקסט לא השתנה, לא פתוח במיון) – החלוקה של Claude מחליפה (`splitApply`); אחרת – נשארת של התלמיד. Claude לא זמין → `cqHold` (סוג `split`).
- **הנתונים:** כל חלק נושא `sp = {g: מזהה הפריט המקורי (הוא נשאר החלק הראשון), o: הטקסט המקורי, n, by: local|claude, t: הטקסט כשפוצל, cuts, cand, c: Claude כבר בדק, m: אוחד ביד}`. החלקים הבאים – `createdAt` של המקור +i, כדי לשמור על הסדר. הטבלה: `settings.splitLearn = {j: {חיבור: משקל}, ex: [{t, items}]}` (`applySplitLearn`, `splitSave`), משקל בין 3− ל־3.
- **"פוצל ל־N · לאחד בחזרה"** (`splitNote`, `.bk-split`): שורה שקטה מתחת לחלק הראשון, כל עוד כל החלקים בדלי (בטלפון ובמחשב). "לאחד בחזרה" (`splitMerge`) – הטקסט המקורי חוזר כפריט אחד, החיבורים שבהם חתך יורדים ב־0.5, והדוגמה נשלחת ל־Claude בפעם הבאה. "✨" – כשהחלוקה של Claude.
- **[הצעה – לאשר עם מתיתיה]:** המשקלים ההתחלתיים והצעדים (0.25 מ־Claude, 0.5 מאיחוד); "ו"+פועל ("לסדר את המחסן ולזרוק את הקרטונים") לא נחתך עד שהמורה מלמד; הלוכד (אנדרואיד) עוד לא מפצל בעצמו – הפריטים שלו מפוצלים כשהם מיובאים לדף.

## צילום של רשימה → פריטים בדלי, ו"לאשר הכל" (7 בדצמבר, ערב)
מתיתיה: צילום של הודעת ווטסאפ עם פירות לקנות נשמר כ"רשימת פירות מאשתי" – רצה שיתפרק. גרסה ראשונה הכניסה לרשימה לבד; **תוקן באותו ערב** (מתיתיה: "לא להעביר דברים מהדלי הלאה בלי אישור. תעשה את הפירוק, אבל תן אפשרות לאשר הכל יחד").
- **`readShot`** מבקש JSON: `{title, items, list, newList}` – `items` רק כשהצילום הוא בעיקר רשימה של דברים לקנות/להביא; `list` = מזהה מתוך רשימות המשתמש (עד 60, נשלחות בפנייה); אחרת `newList`. תשובה שאינה JSON – כמו קודם (הטקסט = השם).
- **`shotToList(id, j)`** (מיד אחרי `readShot`, רק כשהצילום עדיין בדלי, ≥2 פריטים, עד 40): כל פריט = פריט חדש **בדלי** (`Actions.add(null, t, {noSplit})`, `fromShot`, `createdAt` = של הצילום +1… – מיד אחריו). פריט שכבר פתוח ברשימה – לא נוצר (`had`). על הצילום: `shotList:{l: מזהה רשימה|null, nm: שם רשימה חדשה, ids, had}`. **שום דבר לא יוצא מהדלי לבד.**
- **`shotNote(a)`** (`.bk-shotlist`, בטלפון ובמחשב, במקום של `splitNote`): "✨ פורק ל־N (ועוד M שכבר ברשימה) · ל״קניות״ · ✓ לאשר הכל".
- **`shotAccept(id)`**: הפריטים שעוד בדלי נכנסים לרשימה, והצילום – `ref:true` באותה רשימה (חומר עזר, סמל המהדק). רשימה חדשה נוצרת רק כאן (`addProject(nm, null, "list")`). ביטול: `setUndo({kind:"shotList", list, made})` – הכל חוזר לדלי, ורשימה שנוצרה ונשארה ריקה נמחקת. כל פריט אפשר גם למיין לבד, כרגיל.
- **[הצעה – לאשר עם מתיתיה]:** רשימה חדשה כשאין מתאימה (באישור); "בננות" ו"2 קילו בננות" נחשבים שונים; צילום שנקרא לפני הסבב לא מעובד מחדש.

## שיתוף לדלי מווטסאפ – הודעה או הקלטה (7 בדצמבר)
- **הלוכד** (commit `c4a0460`): `ShareActivity` מקבל גם `audio/*` ו־`application/ogg` (הודעה קולית בווטסאפ: שיתוף → "עשיתי"). ההקלטה נשמרת מיד בתור (`Queue.addAudio`: `shots/<id>.audio` + `<id>.wait`, kind `audio`, hint = סוג הקובץ), החלון הולך לרקע (`moveTaskToBack`), ו־`Transcribe` מנסה לתמלל בטלפון עצמו: `decode` (MediaExtractor/MediaCodec → צליל 16bit מונו) ואז `recognize` (`SpeechRecognizer`, על המכשיר כשיש, עברית, `EXTRA_AUDIO_SOURCE` + `EXTRA_SEGMENTED_SESSION` – כל ההקלטה; אנדרואיד 13 ומעלה; מבקש פעם אחת הרשאת מיקרופון, כי המזהה דורש אותה). `Queue.setText` → נשלח (`SendWorker` מדלג על פריט שממתין לתמלול, עד 6 דקות). בלי תמלול – ההקלטה נשלחת בלי טקסט. עד ~2.2MB (כרבע שעה).
- **הודעה כתובה:** הייתה אפשרית כבר; עכשיו שומרת את השורות ועד 2000 תווים (בלוכד, ב־`Code.gs` ובייבוא בדף – פעם נחתכה ל־140).
- **`Code.gs`:** kind `audio` – הצליל (base64) נשמר בלשונית `Shots` כמו צילום; טקסט עד 2000. **צריך לפרסם מחדש את הפריסה.**
- **הדף:** `importFromSheet` – שורת `audio`: הצליל עולה ל־assets (`b64Blob(b64, type)`), פריט בדלי עם `audio`, `audioType`, והטקסט = התמלול או `AUDIO_TEXT` ("הקלטה"). נגן (`audioEl`, `audioUrl`, `.item-audio`) בשורת הדלי (טלפון ומחשב), בכרטיס המיון ובחלון הפעולה. התמלול עובר את הפירוק האוטומטי; ההקלטה נשארת על החלק הראשון.
- **פירוק לפי שורות** (`splitLines`): כל שורה מפוצלת לבד; סימני רשימה (•, -, 1.) יורדים; שורה שנגמרת ב־":" (כותרת, "תזכורת לשבוע:") נשמטת. עד 15 חלקים.
- **"סיימתי" → "עשיתי"** (7 בדצמבר): כפתור הפעולה ב"עכשיו", העיגול בשורה במחשב, הסיור. הקורא של השפה החופשית מבין את שניהם.

## בלי "ביום", והתאריך בכרטיס הפעולה (7 בדצמבר, ערב)
מתיתיה, על צילום של חוזרת ("ביום ד׳ ↻ · דדליין ליום ד׳ · ↻ כל שבוע, ביום ד'"): "תראה איזה בלגן", "אין ביום, נפטרנו מזה".
- **"ביום" (`dates.plan`) לא נשמר יותר.** `noPlan(cur, patch)` ב־`store.updateAction`/`setAction` מתרגם כל `plan` שמגיע מכל מקום (ניחוש במיון, כפתור בסקירה, שעה מהטקסט, הלוכד): בלי דדליין ובלי ממתין – נעשה דדליין לאותו יום (חד־פעמית: גם `hide:{n:0,u:"d"}` = "מופיע רק ביום עצמו", כמו שהיה); ליד דדליין או ממתין – נמחק (באותו יום – השעה עוברת לדדליין). `event:"plan"` → `"deadline"` או `null`.
- **ההמרה (`datesV2`)** עושה את אותו דבר לכל הפעולות הפתוחות בטעינה, כולל חוזרות שהיה להן גם "ביום" וגם דדליין.
- **"לדלג הפעם"/"להשהות עד"** בחוזרת בלי תאריך – יוצרים דדליין. **"למצוא לזה שעה" / "לשריין זמן ביומן"** – `slotPatch`: בלי דדליין – הדדליין הוא היום והשעה שנבחרו (והשבב פותח את האירוע); דדליין באותו יום – מקבל את השעה; דדליין ביום אחר – נשאר, והשעה רק ביומן.
- **כרטיס הפעולה:** `dueChips(a, id, true)` – בחוזרת השבב הראשון אומר את החזרה פעם אחת: "↻ כל שבוע, עד יום ד׳" (+ "הבאה: …" כשזו לא פשוט הפעם הבאה, + שעה). מתחתיו שורה שקטה `ad-qrow`: לדלג הפעם · להשהות עד… · למצוא לזה שעה. בשורות הרשימה – כמו קודם.
- **תיקון (מתיתיה, צילום 16:08: "עדיין עם כפילויות"):** ה־`update` של ה־db בארטיפקט ממזג אובייקטים מקוננים מפתח־מפתח, אז מפתח שהוסר (`dates.plan`, שעה, `hide`, `ord`…) נשאר במסמך השמור. עכשיו `store.updateAction`/`updateProject` כותבים את המסמך כולו (`set` של `wholeDoc(cur, patch)`). ההמרה בטעינה מנקה את ה"ביום" שנשארו. **לשים לב:** שדות שהוסרו בעבר ונשארו בגלל זה (למשל שעה שנמחקה) – עדיין שם; מה שנראה מוזר – לדווח.
- **ניסוח הדדליין (מתיתיה, 7 בדצמבר: "יש רק סוג אחד של דדליין"):** השבב בלי המילה "דדליין" – "להיום", "למחר", "ליום ד׳", "ל-14 בדצמ׳" (שעבר: "אתמול" / "ל-5 בדצמ׳", באדום). "מופיע רק ביום עצמו" – כמו קודם, "ביום ד׳". (`entryLabel`.) הטקסט "דדליין" נשאר בחלון התאריך, בפרויקטים ובסיור.
- **הזזה של פעם אחת בחוזרת (מתיתיה, 7 בדצמבר: "שינוי תאריך של אירוע חוזר משפיע רק על החזרה הספציפית"):** נבדק – ב"כל שבוע" בלי יום, ב"כל חודש" וכו' הזזה של פעם אחת הזיזה את כל הבאות (הבאה נספרה מהתאריך המוזז). עכשיו `slot` = התאריך הקבוע של הפעם הזו: `store.updateAction` רושם אותו כשמשנים תאריך ביד (לא בתזוזות האוטומטיות, שמעבירות `noPP`), מוחק כשחוזרים אליו או כשהחוק משתנה. `regularDates(a)` – התאריכים בלי ההזזה; ממנו סופרים ב־`spawnRecurrence`, "לדלג הפעם" ו"להשהות עד". העותק הבא – בלי `slot`. ("מאז שעשיתי" – כמו קודם, נספר מיום הביצוע.)
