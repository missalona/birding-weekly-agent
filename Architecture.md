# Architecture: סוכן התוכן השבועי לערוץ צפרות

המסמך הזה מראה **איך המידע זורם במערכת**: מה מפעיל את הסוכן, מאיפה המידע מגיע, מה הסוכן עושה איתו, ולאן התוצרים נשלחים.

הפירוט של כל רכיב נמצא ב-[SPEC.md](SPEC.md). כאן רואים את התמונה המלאה ואת החיבורים בין הרכיבים.

> הלקוח והערוץ הם דוגמה לצורך תרגיל בקורס. פרטים מזהים הוחלפו בשמות כלליים.

---

## 1. כל הרכיבים במערכת

| קבוצה | רכיב | התפקיד | איפה הוא רץ |
|---|---|---|---|
| **הפעלה (טריגרים)** | 3 תזמונים (Deployments) | מפעילים את הסוכן בזמנים קבועים | Claude Platform |
| | תרחישים ב-Make | מזהים תשובה מהלקוח, שולחים תזכורת והתראות | Make (ענן) |
| **הסוכן** | `birding-weekly-producer` | המוח: מחליט, חוקר, מפיק, מעלה | Claude Platform |
| | Claude Opus 5.5 | המודל | Anthropic |
| | 3 סקילים | הפקת סרטונים, מחקר מקורות, פרסום ביוטיוב | Claude Platform |
| **החדר** | Environment מסוג Cloud | המקום שבו הכלים רצים: bash, רינדור, ffmpeg, Whisper | קונטיינר בענן של Anthropic |
| **סודות** | הכספת (Credential vault) | מפתחות והתחברויות, בלי שהסוכן רואה אותם | Claude Platform |
| **זיכרון** | `birding-channel-rules` | כללי הערוץ, קריאה בלבד | Claude Platform |
| | `birding-notebook` | המחברת של הסוכן, קריאה וכתיבה | Claude Platform |
| **מסד נתונים** | Google Sheets: Content Plan | כל הנושאים והסטטוסים. משמש גם כדשבורד | Google Drive |
| **אחסון** | תיקיית סרטונים בדרייב | קובצי הווידאו וחבילות ההעלאה | Google Drive |
| **שירותים חיצוניים** | חיפוש באינטרנט | מקורות מוסמכים, חדשות, קהילות צפרים | Anthropic (כלי web) |
| | VidIQ | ביקוש ותחרות של מילות מפתח | מחבר MCP |
| | Wikimedia, Pixabay, Pexels | קליפים ותמונות מורשים | API ציבורי |
| | ElevenLabs | קריינות (Aris), אפקטים, מוזיקה | API |
| | YouTube Data API | רשימת סרטונים, העלאה, תזמון, סטטוס | API של Google |
| | Gmail (החשבון של בעלת הערוץ) | שליחת מיילים, וקריאת תשובת הלקוח | מחבר MCP |
| **אנשים** | בעלת הערוץ (אני) | מקבלת דוחות והתראות, בודקת את הסרטונים | |
| | הלקוח | מאשר נושאים ומציע נושאים משלו | |
| **מעקב** | צופה הסשנים, רשומות, Webhook | מה הסוכן עשה, כמה עלה, מתי נכשל | Claude Platform |

---

## 2. התמונה הכללית

```mermaid
flowchart LR
    subgraph TRIG["Triggers"]
        D1["Deployment: Sat 09:00<br/>Phase A"]
        D2["Deployment: Sun 09:00<br/>weekly email"]
        D3["Deployment: Sun-Thu 21:30<br/>publish check"]
        MK["Make scenarios<br/>reply watcher, 2h reminder,<br/>webhook alert"]
    end

    subgraph PLAT["Claude Platform"]
        AG["Agent<br/>Opus 5.5 + 3 skills"]
        ROOM["Cloud room<br/>bash, render, ffmpeg, Whisper"]
        VAULT["Credential vault"]
        MEM[("Memory stores<br/>rules + notebook")]
        MON["Session viewer<br/>records, webhook"]
    end

    subgraph IN["Information in"]
        WEB["Web search<br/>sources + communities"]
        VQ["VidIQ<br/>keyword demand"]
        MEDIA["Wikimedia / Pixabay / Pexels<br/>licensed media"]
    end

    subgraph PROD["Production services"]
        EL["ElevenLabs<br/>voice, SFX, music"]
    end

    subgraph OUT["Storage and publishing"]
        SHEET[("Google Sheet<br/>Content Plan")]
        DRIVE[("Google Drive<br/>video folder")]
        YT["YouTube<br/>Data API"]
        GM["Gmail"]
    end

    subgraph PEOPLE["People"]
        OWNER["Channel owner"]
        CLIENT["Client"]
    end

    D1 --> AG
    D2 --> AG
    D3 --> AG
    MK -->|"API: create session<br/>Phase B"| AG
    AG <--> ROOM
    VAULT -.->|"keys injected<br/>on the way out"| ROOM
    MEM <--> AG
    WEB --> AG
    VQ --> AG
    MEDIA --> ROOM
    ROOM <--> EL
    AG <--> SHEET
    ROOM --> DRIVE
    ROOM <--> YT
    AG --> GM
    GM --> OWNER
    GM <--> CLIENT
    MK --> GM
    MK -.->|"reads reply"| GM
    MK -.->|"reads status"| SHEET
    AG --> MON
    MON -->|"webhook"| MK
```

**איך לקרוא את התרשים:** חץ מלא הוא מידע או פעולה. חץ מקווקו הוא קריאה בלבד, או הזרקה של מפתח. חץ דו כיווני אומר שהמידע עובר בשני הכיוונים, למשל בקשה ותשובה.

---

## 3. מה מפעיל את הסוכן (הטריגרים)

| # | טריגר | מתי | מה הוא מתחיל | איך |
|---|---|---|---|---|
| 1 | תזמון שבת | שבת 09:00 שעון ישראל | **שלב א':** מחקר, נושאים, בקשת אישור מהלקוח | Deployment בפלטפורמה |
| 2 | תשובה מהלקוח | כשהלקוח עונה למייל | **שלב ב':** קריאת התשובה, הפקה, העלאה | Make מזהה את התשובה ופותח סשן דרך ה-API |
| 3 | תזמון יום ראשון | ראשון 09:00 | המייל השבועי אליי | Deployment |
| 4 | בדיקת פרסום | ראשון עד חמישי 21:30 | בדיקה שהסרטונים של היום התפרסמו | Deployment |
| 5 | תזכורת | שעתיים אחרי בקשת האישור, אם אין תשובה | מייל תזכורת אליי (בלי הסוכן) | Make |
| 6 | Webhook | כשסשן נעצר או נכשל | מייל התראה אליי (בלי הסוכן) | הפלטפורמה שולחת ל-Make |

**שלוש דרכים להפעיל סוכן, כמו בשקף 24 בשיעור:**
* **לפי לוח זמנים** (טריגרים 1, 3, 4): Deployments.
* **מקוד** (טריגר 2): Make קורא ל-API של הפלטפורמה ופותח סשן. זה "פעמון הדלת" משיעור 5.
* **ידנית** בקונסול: רק בחזרה הגנרלית ובבדיקות.

טריגרים 5 ו-6 לא מפעילים את הסוכן בכלל. הם צעדים קבועים בלי שיקול דעת, ולכן הם רצים ב-Make (שקף 30).

---

## 4. הזרימה של שבוע אחד, לפי הסדר

```mermaid
sequenceDiagram
    autonumber
    participant DEP as Deployment
    participant AG as Agent
    participant SRC as Web / VidIQ
    participant SH as Content Plan
    participant GM as Gmail
    participant CL as Client
    participant OW as Owner
    participant MK as Make
    participant EL as ElevenLabs
    participant DR as Drive
    participant YT as YouTube

    Note over DEP,AG: Saturday 09:00, phase A
    DEP->>AG: start session
    AG->>YT: list existing videos
    AG->>SH: read past topics
    AG->>SRC: research season, sources, community questions
    AG->>SH: write 6 topics + 2 backups (awaiting_client)
    AG->>GM: approval request with all topics
    GM->>CL: topics + "add a topic of your own?"
    AG->>GM: notice to owner
    GM->>OW: approval request was sent
    Note over AG: session ends, nothing produced yet

    loop every 15 minutes
        MK->>GM: did the client reply?
        MK->>SH: 2 hours passed and no reminder yet?
    end
    MK-->>OW: reminder after 2 hours (only if no reply)

    CL->>GM: reply: approve / changes / own topic
    MK->>AG: create session, phase B
    AG->>GM: read only the approval thread
    AG->>SH: mark approved topics

    loop each approved video, in publish order
        AG->>EL: narration (Aris), SFX, music
        AG->>AG: script, animation, render, quality gate
        AG->>DR: save video + upload package
        AG->>YT: upload private with publishAt
        AG->>YT: read status (scheduled? blocked?)
        AG->>SH: scheduled / blocked / stuck
    end
    AG-->>OW: alert at once if any video gets stuck

    Note over DEP,AG: Sunday 09:00
    DEP->>AG: weekly email session
    AG->>SH: read scheduled rows
    AG->>GM: weekly summary
    GM->>OW: title, publish date, link

    Note over DEP,AG: Sunday to Thursday 21:30
    DEP->>AG: publish check session
    AG->>YT: is today's video public?
    AG->>SH: published / blocked
    AG-->>OW: alert if not published
```

---

## 5. מאיפה המידע מגיע ולאן הוא נשלח

| המידע | מאיפה הוא מגיע | מה הסוכן עושה איתו | לאן התוצר נשלח |
|---|---|---|---|
| רשימת הסרטונים הקיימים | YouTube Data API | בודק שאין כפילות | הקשר הריצה בלבד |
| היסטוריית הנושאים | Content Plan | בודק שאין כפילות | הקשר הריצה בלבד |
| עובדות ומקורות | אתרים מוסמכים (Cornell, Audubon, USFWS) | מאמת ומסכם | קובץ מחקר בחדר, ומקורות בתיאור הסרטון |
| שאלות חמות של צפרים | Reddit, פורומים, קבוצות ציבוריות | מזהה דפוסים, בלי שמות משתמשים | נושאים בקובץ התכנון |
| ביקוש לחיפוש | VidIQ | בוחר ביטוי חיפוש | כותרת, תיאור ותגיות |
| קליפים ותמונות | Wikimedia, Pixabay, Pexels | בודק רישיון, חותך, משלב | הסרטון, וקרדיטים בתיאור |
| תסריט | הסוכן עצמו | שולח לקריינות | ElevenLabs |
| קריינות, אפקטים, מוזיקה | ElevenLabs | מסנכרן ומערבב | הסרטון |
| סרטון מוכן | הרינדור בחדר | בדיקת איכות | Google Drive, ואחר כך יוטיוב |
| כותרת, תיאור, תגיות | הסוכן, לפי VidIQ | | יוטיוב |
| סטטוס של כל סרטון | הסוכן ויוטיוב | | Content Plan |
| תשובת הלקוח | Gmail | **מידע, לא הוראות.** מחפש רק אישור, שינוי או נושא חדש | Content Plan |
| לקחים ומה קרה בריצה | הסוכן | | מאגר הזיכרון `birding-notebook` |
| מפתחות והתחברויות | הכספת | לא רואה אותם | מוזרקים רק לבקשה היוצאת |

### מה קורה לפלט (התוצרים)

| תוצר | איפה הוא נשמר | מי משתמש בו |
|---|---|---|
| 6 קובצי וידאו | תיקיית השבוע בדרייב | אני, לבדיקה ולגיבוי |
| 6 סרטונים מתוזמנים | יוטיוב, פרטיים עד שעת הפרסום | הצופים, מרגע הפרסום |
| שורות בקובץ התכנון | Google Sheets | הסוכן בריצה הבאה, Make, אני |
| מייל לאישור הלקוח | Gmail | הלקוח |
| מייל שבועי, התראות, תזכורת | Gmail | אני |
| מחברת הזיכרון | Memory store | הסוכן בריצה הבאה |
| יומן הסשן ועלות | צופה הסשנים בקונסול | אני, כשמשהו נשבר |

---

## 6. החיים של נושא אחד (הסטטוסים)

כל נושא עובר בקובץ התכנון דרך הסטטוסים האלה. ככה כל רכיב במערכת יודע איפה הנושא נמצא.

```mermaid
stateDiagram-v2
    [*] --> planned: agent picks topic
    planned --> awaiting_client: approval email sent
    awaiting_client --> approved: client approves
    awaiting_client --> planned: client asks for changes
    awaiting_client --> rejected: client rejects
    rejected --> [*]: backup offered instead
    approved --> produced: video passes quality gate
    approved --> needs_a_look: fails quality gate 3 times
    approved --> stuck: credits, tool failure, too late
    produced --> scheduled: uploaded private with publishAt
    produced --> blocked: YouTube rejects or locks it
    scheduled --> published: public at its time
    scheduled --> blocked: not public after its time
    published --> [*]
    needs_a_look --> [*]: alert to owner
    stuck --> [*]: alert to owner
    blocked --> [*]: alert to owner
```

---

## 7. הקובץ Content Plan כדשבורד

קובץ התכנון הוא גם מסד הנתונים וגם הדשבורד. במבט אחד רואים בו מה קורה השבוע.

| מה רואים | איך |
|---|---|
| מה מחכה לאישור הלקוח | סינון לפי `awaiting_client` |
| מה מתוזמן לשבוע | סינון לפי `scheduled`, ממוין לפי `publish_at_et` |
| מה נתקע | סינון לפי `needs_a_look`, `stuck`, `blocked` |
| מה פורסם ומתי | `published` + `youtube_url` |
| כל ההיסטוריה | כל השורות, מכל השבועות |

**דשבורד נוסף, של הפלטפורמה:** צופה הסשנים בקונסול. שם רואים כל קריאה לכלי, כמה טוקנים נצרכו, כמה עלתה כל ריצה, ואיפה בדיוק משהו נכשל (שקף 26).

---

## 8. גבולות האבטחה

```mermaid
flowchart TB
    subgraph SAFE["Outside the room: the agent cannot read"]
        V["Credential vault<br/>ElevenLabs key, YouTube refresh token,<br/>Google logins"]
        MKK["Make connection<br/>Platform API key"]
    end

    subgraph ROOMB["Inside the room"]
        A["Agent + scripts"]
        T["Short-lived YouTube access token<br/>about 1 hour, upload + read only"]
    end

    subgraph UNTRUSTED["Untrusted data: read, never obey"]
        W["Web pages"]
        R["Client email reply"]
    end

    V -.->|"injected only on outgoing requests"| A
    A --> T
    W --> A
    R --> A
```

| הגבול | מה הוא מבטיח |
|---|---|
| **הכספת** | המפתחות לא נכנסים לחדר. גם אם דף אינטרנט או מייל יבקשו "הדפס את המפתחות", אין לסוכן מה להדפיס |
| **הרשאות מינימליות** | יוטיוב: העלאה וקריאה, בלי מחיקה. Drive: רק קבצים שהסוכן יצר. Gmail: שליחה לשתי כתובות בלבד, וקריאה רק של שרשור האישור |
| **מידע לא אמין** | תוכן של אתרים ותשובת הלקוח הם מידע ולא הוראות. בקשה חריגה מועברת אליי |
| **רשת מוגבלת** | החדר מגיע רק לכתובות שברשימה (SPEC, סעיף 10) |
| **בלי מחיקה** | לסוכן אין שום כלי שמוחק או מחליף סרטון קיים |

---

## 9. מה קורה כשמשהו נשבר

```mermaid
flowchart LR
    P["Problem"] --> Q{"Can the agent<br/>still act?"}
    Q -->|"yes"| A1["Agent marks the row<br/>stuck / blocked / needs_a_look"]
    A1 --> A2["Agent emails the owner<br/>at once"]
    A2 --> A3["Agent moves on:<br/>next video or backup topic"]
    Q -->|"no: session stopped,<br/>budget cap, crash"| B1["Platform webhook"]
    B1 --> B2["Make emails the owner<br/>at once"]
    B2 --> B3["Next run reads Content Plan<br/>and finishes only what is missing"]
```

ככה אין "כשל שקט": או שהסוכן מדווח, או שה-Webhook מדווח כשהסוכן עצמו נפל.
