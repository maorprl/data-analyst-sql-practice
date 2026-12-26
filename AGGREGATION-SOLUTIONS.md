# פתרונות — תרגול אגרגציות

**46 שאלות פתורות · 19 פתרונות חלופיים · GoogleSQL (BigQuery) · גרסה 0.10**

מסמך מנחה בלבד. אין להציג את הדפוס, השלבים או הקוד לפני ניסיון עצמאי או בקשה מפורשת לפתרון. [מסמך השאלות](AGGREGATION-PRACTICE.md).

המספור רציף מ־1 עד 46 ותואם למסמך השאלות.

## רצף פדגוגי ומפת כיסוי — למנחה

| שלב | מוקד | סדר השאלות | תפקיד |
|---|---|---|---|
| 1 | אגרגציה רגילה | 1–3 | הקניה, שילוב |
| 2 | אגרגציה מקובצת וסינון קבוצות | 4–9 | הקניה, שילוב |
| 3 | אגרגציה מותנית ומקובצת־מותנית | 10–17 | הקניה, שילוב, חזרה |
| 4 | אגרגציה בשילוב JOIN ללא אגרגציה מקדימה | 18–21 | הקניה, שילוב |
| 5 | אגרגציה מותנית בשילוב JOIN ללא אגרגציה מקדימה | 22–24 | שילוב |
| 6 | אגרגציה על אגרגציה בטבלה אחת — הקניית CTE | 25–28 | הקניה, שילוב |
| 7 | אגרגציה מקדימה למניעת התנפחות — רגילה ומותנית | 29–32 | הקניה, שילוב |
| 8 | תלויות חישוב ושילוב טבלאות | 33–35 | הקניה, שילוב |
| 9 | הקניה של שילובים מורכבים | 36–38 | הקניה בהנחיה |
| 10 | תרגול עצמאי משולב | 39–46 | חזרה עצמאית |

- שאלה 8 מקדימה את האגרגציה על אגרגציה: מחזירים קבוצות מסוננות, ובהמשך בשאלה 25 סופרים אותן. שאלה 9 משלבת שני תנאים קבוצתיים.
- שאלות 10–11 מקנות ספירה מותנית ולאחריה ספירה ייחודית מותנית. שאלות 12–13 עוברות לסכימה ולממוצע מותנים. התנהגות NULL מוסברת רק ככל שהיא דרושה להבנת המדד, ולא כתרגיל טיפול בערכים חסרים.
- שאלה 17 משלבת סינון קבוצות לפי מדד מותנה לאחר הקניית שני הרכיבים בנפרד.
- שאלות 18–21 מקנות לפי הסדר: חיבור ללא התנפחות, מדד שאינו נפגע מהתנפחות, COUNT DISTINCT למזהה משוכפל, MAX/MIN לערך קבוע ברמת הקבוצה. שאלות 22–24 משלבות ספירה וסכימה מותנות ללא התנפחות וספירה ייחודית מותנית לאחר התנפחות. לפני החיבור בודקים ייחודיות של מפתחות וגרעין כל מקור. משאלה 19 בודקים את מספר השורות ואת התאמת המדדים לאוכלוסיית המקור, כחלק מבדיקת נכונות ולא כנושא נפרד.
- שאלות 25–28 מקנות אגרגציה על אגרגציה בטבלה אחת, ובתוך כך את השימוש ב־CTE ובשאילתת משנה לייצוג תוצאת ביניים. בשאלה 25 אפשר להציג את הסיכום הפנימי לבדו לפני שמשתמשים בו בשאילתה החיצונית. מטרת הסדר היא להקנות את הכלי לפני שימוש בו לצד JOIN והתנפחות.
- שאלות 29–32 מיישמות את הכלי להתאמת גרעין לפני החיבור, תחילה במקור אחד ולאחר מכן בשני מקורות בלתי תלויים, וממשיכות לסכימה מותנית מצד האחד עם תנאי מצד הרבים ולאגרגציות מותנות בשילוב כמה מקורות מרובי רשומות. שאלות 33–35 חוזרות לתלות במדד כללי ולאגרגציה על אגרגציה בשילוב JOIN.
- שאלות 36–38 הן הקניה בהנחיה של תלויות מורכבות, קיבוץ לפני JOIN ושימור אוכלוסייה, בהתאמה. אין לדרוש ניסיון עצמאי במיומנות חדשה כאילו כבר נלמדה; אפשר להסביר אם נדרש בלי לחשוף את פתרון השאלה לפני ניסיון או בקשה.
- בשאלות התרגול העצמאי אין לחשוף את הסיווג לפני ניסיון. במהלך הקניה מחברים לתרגיל הקודם לפי הצורך, נותנים משוב הסברי קצר ולא חוזרים על הכרעות שכבר התקבלו.
- שאלות 16 ו־39–40 מאפשרות חזרה והבחנה בין דפוסים, ולא מוצגות כמנגנון חדש בכל פעם.

## השוואה בין CTE לשאילתת משנה

בשאלות 25–38, 40, 42–43 ו־45–46 מוצגים שני מימושים. בכל אחת נשמר הפתרון המקורי ולצידו פתרון חלופי והסבר בחירת כלי. שאלות 33 ו־42 מתחילות בשאילתת משנה סקלארית ולכן החלופה היא CTE; שאלה 38 מדגימה EXISTS. הבדלי סגנון אינם הבדלי נכונות כששני המימושים עונים על אותה דרישה. בשאלות הישירות לא נוספו CTE או שאילתות משנה מלאכותיים.

## נקודות עקרוניות

- קיבוץ ומותנות הם שני ממדים עצמאיים; הם יכולים להופיע יחד. כמה פונקציות אגרגציה באותה רמת פירוט אינן בהכרח שלבים תלויים.
- אם המדד שעליו בודקים תנאי או מבצעים חישוב נוסף אינו קיים ברמת שורת המקור, יש לברר כיצד לייצר אותו. אין להסיק מהיעדרו בלבד שנדרשת אגרגציה: ייתכן שנדרש JOIN, ביטוי ברמת שורה או בדיקת קיום.
- אגרגציה על אגרגציה: הקלט או ההכרעה של החישוב הבא תלויים בתוצאה של אגרגציה קודמת. במובן הצר, שלב חיצוני מאגד תוצאות של קבוצות קודמות. שאלות 33 ו־42 הן מקרים סמוכים של תלות במדד כללי, ושאלה 8 בודקת סינון קבוצה בלבד. שאלה 38 בודקת קיום לצד אגרגציה; מימוש אחד משתמש בקיבוץ מוקדם, אך אינו הכרחי.
- אפשר להשיג תוצאה שקולה לעיתים בלי CTE או בלי שתי אגרגציות כתובות. כל פתרון נכון מתקבל. חיבור טבלאות אינו כשלעצמו אגרגציה.
- טבלאות השלבים להלן מתארות את המבנה הלוגי (גרעין ועמודות עיקריות), ולא תוצאות נתונים שנמדדו. בשלב קלט מוצגות עמודות רלוונטיות בלבד; הן אינן רשימה מלאה.
- SQL נכתב לסכמת הפרויקט ונבדק בביקורת סטטית בלבד; לא הורץ על BigQuery. כל התקופות לפי UTC וכללים עסקיים לפי [המאגר המקורי](Interview-Shop-Clean-Practice-68-Reviewed.md#כללי-עבודה-אחידים).

### שאלה 1 — היקף הזמנות

**דפוס מרכזי:** אגרגציה רגילה.

**מיומנויות נלוות:** סינון תאריך.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | הזמנה | `order_id`, `order_date` |
| פלט | כלל התקופה | `order_count` |

```sql
SELECT COUNT(*) AS order_count
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01';
```

**דגשים:** סופרים הזמנות, לא לקוחות. אין צורך בקיבוץ.

### שאלה 2 — הכנסה שנתית ושווי הזמנה ממוצע

**דפוס מרכזי:** אגרגציה רגילה.

**מיומנויות נלוות:** SUM, AVG, סינון תאריך, כמה מדדים במקביל.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | הזמנה | `amount`, `order_date` |
| פלט | כלל התקופה | `revenue`, `avg_order_amount` |

```sql
SELECT SUM(amount) AS revenue,
  AVG(amount) AS avg_order_amount
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01';
```

**דגשים:** שני המדדים מחושבים במקביל על אותה אוכלוסיית הזמנות. בכל מדד משתמשים בסכום שכבר קיים ברמת ההזמנה. הממוצע הוא להזמנה ולא ללקוח; אין צורך בקיבוץ או בחישוב מקדים.

### שאלה 3 — מספר קונים

**דפוס מרכזי:** אגרגציה רגילה.

**מיומנויות נלוות:** COUNT DISTINCT.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | הזמנה | `customer_id` |
| פלט | כלל התקופה | `buyer_count` |

```sql
SELECT COUNT(DISTINCT customer_id) AS buyer_count
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01';
```

**דגשים:** מזהה הלקוח קיים בשורה; ייחודיות אינה מחייבת אגרגציה מקוננת.

### שאלה 4 — פעילות לקוחות

**דפוס מרכזי:** אגרגציה מקובצת.

**מיומנויות נלוות:** GROUP BY.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | הזמנה | `customer_id` |
| פלט | לקוח | `customer_id`, `order_count` |

```sql
SELECT customer_id, COUNT(*) AS order_count
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
GROUP BY customer_id;
```

**דגשים:** מבקשים שורה ללקוח, לא מספר לקוחות.

### שאלה 5 — הכנסות חודשיות

**דפוס מרכזי:** אגרגציה מקובצת.

**מיומנויות נלוות:** DATE_TRUNC.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | הזמנה | `order_date`, `amount` |
| פלט | חודש | `month`, `revenue` |

```sql
SELECT DATE_TRUNC(order_date, MONTH) AS month, SUM(amount) AS revenue
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
GROUP BY month;
```

**דגשים:** אין דרישה להשלים חודשים ללא הזמנות.

### שאלה 6 — פרופיל רכישות

**דפוס מרכזי:** אגרגציה מקובצת.

**מיומנויות נלוות:** כמה מדדים באותו קיבוץ.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | הזמנה | `customer_id`, `amount` |
| פלט | לקוח | `customer_id`, `order_count`, `total_spend`, `avg_order_amount` |

```sql
SELECT customer_id, COUNT(*) AS order_count,
  SUM(amount) AS total_spend, AVG(amount) AS avg_order_amount
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
GROUP BY customer_id;
```

**דגשים:** שלוש אגרגציות מקבילות, ללא תלות ביניהן.

### שאלה 7 — כמות יחידות לפי מוצר

**דפוס מרכזי:** אגרגציה מקובצת.

**מיומנויות נלוות:** גרעין פריט, SUM.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | שורת פריט | `product_id`, `quantity` |
| פלט | מוצר | `product_id`, `units` |

```sql
SELECT product_id, SUM(quantity) AS units
FROM `interview_shop_clean.order_items`
GROUP BY product_id;
```

**דגשים:** COUNT של שורות פריט אינו מספר יחידות.

### שאלה 8 — רשימת קונים חוזרים

**דפוס מרכזי:** אגרגציה מקובצת.

**מיומנויות נלוות:** HAVING.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | הזמנה | `customer_id` |
| פלט | לקוח | `customer_id`, `order_count — רק קבוצות מתאימות` |

```sql
SELECT customer_id, COUNT(*) AS order_count
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
GROUP BY customer_id
HAVING COUNT(*) >= 4;
```

**דגשים:** סינון קבוצות אינו לבדו אגרגציה שנייה; בניגוד לשאלה 25, אין ספירה של הקבוצות.

### שאלה 9 — קונים פעילים בעלי הוצאה גבוהה

**דפוס מרכזי:** אגרגציה מקובצת + סינון קבוצות לפי שני מדדים.

**מיומנויות נלוות:** GROUP BY, COUNT, SUM, HAVING, AND.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור לאחר סינון התקופה | הזמנה | `customer_id`, `amount`, `order_date` |
| סיכום לקוח | לקוח | `customer_id`, `order_count`, `total_spend` |
| פלט לאחר סינון קבוצות | לקוח העומד בשני התנאים | `customer_id`, `order_count`, `total_spend` |

```sql
SELECT customer_id, COUNT(*) AS order_count,
  SUM(amount) AS total_spend
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
GROUP BY customer_id
HAVING COUNT(*) >= 4 AND SUM(amount) >= 5000;
```

**דגשים:** מסננים את התקופה ברמת הזמנה לפני האגרגציה. שני הספים נבדקים ברמת הלקוח אחרי הקיבוץ והם חייבים להתקיים יחד. התוצאה היא רשימת לקוחות עם המדדים שלהם, לא ספירה של הלקוחות שנותרו; לכן אין צורך באגרגציה נוספת.

### שאלה 10 — התפלגות סכומי הזמנות

**דפוס מרכזי:** אגרגציה מותנית.

**מיומנויות נלוות:** COUNTIF.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | הזמנה | `amount` |
| פלט | כלל התקופה | `large_orders`, `small_orders` |

```sql
SELECT COUNTIF(amount >= 1000) AS large_orders,
  COUNTIF(amount < 1000) AS small_orders
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01';
```

**דגשים:** התנאי נבדק בכל הזמנה; אין לקבץ לקוחות.

### שאלה 11 — קונים לפי סכום הזמנה

**דפוס מרכזי:** אגרגציה מותנית ללא קיבוץ — ספירת ערכים ייחודיים.

**מיומנויות נלוות:** COUNT DISTINCT, CASE WHEN, NULL.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור לאחר סינון התקופה | הזמנה | `customer_id`, `amount`, `order_date` |
| קלט למדדים (ביטויים ברמת שורה) | הזמנה | מזהה לקוח מתאים לכל תנאי, או NULL |
| פלט | כלל התקופה | `large_order_buyers`, `small_order_buyers` |

```sql
SELECT COUNT(DISTINCT CASE WHEN amount >= 1000 THEN customer_id END)
    AS large_order_buyers,
  COUNT(DISTINCT CASE WHEN amount < 1000 THEN customer_id END)
    AS small_order_buyers
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01';
```

**דגשים:** הביטוי המותנה מחזיר מזהה לקוח רק עבור הזמנה שעומדת בתנאי, ואחרת NULL. COUNT DISTINCT מתעלם מ־NULL וסופר כל מזהה פעם אחת בכל מדד. שני המדדים אינם אוכלוסיות זרות בהכרח: לקוח שביצע הזמנות בשתי המדרגות יכול להיספר בשתיהן. התנאי חל על סכום הזמנה בודדת, לא על סך ההוצאה ללקוח; אין צורך בקיבוץ מקדים.

### שאלה 12 — הכנסות לפי סכום הזמנה

**דפוס מרכזי:** אגרגציה מותנית ללא קיבוץ — סכימה מותנית.

**מיומנויות נלוות:** SUM, CASE WHEN, סינון תאריך.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | הזמנה | `amount`, `order_date` |
| קלט למדדים (ביטויים ברמת שורה) | הזמנה | סכום ההזמנה אם היא עומדת בתנאי, ואפס אחרת |
| פלט | כלל התקופה | `large_revenue`, `small_revenue` |

```sql
SELECT SUM(CASE WHEN amount >= 1000 THEN amount ELSE 0 END) AS large_revenue,
  SUM(CASE WHEN amount < 1000 THEN amount ELSE 0 END) AS small_revenue
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01';
```

**דגשים:** בספירה מותנית סופרים את ההזמנות שעומדות בתנאי; בסכימה מותנית סוכמים את סכומי ההזמנות שעומדות בתנאי. שני המדדים מחושבים במקביל על הזמנות 2025, ולא נדרש קיבוץ או חישוב מקדים.

### שאלה 13 — שווי לפי מדרגת הזמנה

**דפוס מרכזי:** אגרגציה מותנית.

**מיומנויות נלוות:** AVG, IF, NULL.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | הזמנה | `amount` |
| פלט | כלל התקופה | `avg_large`, `avg_small` |

```sql
SELECT AVG(IF(amount >= 1000, amount, NULL)) AS avg_large,
  AVG(IF(amount < 1000, amount, NULL)) AS avg_small
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01';
```

**דגשים:** AVG מתעלמת מ־NULL, ולכן הזמנה שאינה עומדת בתנאי אינה משתתפת בממוצע. אפס במקום NULL היה מכניס הזמנות לא רלוונטיות למכנה. אם אין הזמנות מתאימות, הממוצע נשאר NULL.

### שאלה 14 — שיעור הזמנות גדולות

**דפוס מרכזי:** אגרגציה מותנית.

**מיומנויות נלוות:** COUNTIF, SAFE_DIVIDE.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | הזמנה | `amount` |
| פלט | כלל התקופה | `large_pct` |

```sql
SELECT 100 * SAFE_DIVIDE(COUNTIF(amount >= 1000), COUNT(*)) AS large_pct
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01';
```

**דגשים:** המונה והמכנה מחושבים על אותה אוכלוסייה, במקביל; אין אגרגציה על אגרגציה.

### שאלה 15 — מדרגות הזמנה חודשיות

**דפוס מרכזי:** אגרגציה מקובצת ומותנית.

**מיומנויות נלוות:** DATE_TRUNC, COUNTIF.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | הזמנה | `order_date`, `amount` |
| פלט | חודש | `month`, `large_orders`, `small_orders` |

```sql
SELECT DATE_TRUNC(order_date, MONTH) AS month,
  COUNTIF(amount >= 1000) AS large_orders,
  COUNTIF(amount < 1000) AS small_orders
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
GROUP BY month;
```

**דגשים:** מקבצים לפי חודש ובודקים את הסכום בכל הזמנה.

### שאלה 16 — תוצאות ניסיונות תשלום

**דפוס מרכזי:** אגרגציה מקובצת ומותנית.

**מיומנויות נלוות:** COUNTIF, TIMESTAMP.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | ניסיון תשלום | `customer_id`, `status`, `attempted_at` |
| פלט | לקוח | `customer_id`, `successes`, `failures` |

```sql
SELECT customer_id, COUNTIF(status = 'success') AS successes,
  COUNTIF(status = 'failed') AS failures
FROM `interview_shop_clean.payments`
WHERE attempted_at >= TIMESTAMP '2025-01-01 00:00:00+00' AND attempted_at < TIMESTAMP '2026-01-01 00:00:00+00'
GROUP BY customer_id;
```

**דגשים:** סופרים ניסיונות גם אם order_id חסר.

### שאלה 17 — קונים עם הזמנות גדולות

**דפוס מרכזי:** אגרגציה מקובצת ומותנית + סינון קבוצות לפי מדד מותנה.

**מיומנויות נלוות:** GROUP BY, COUNT, COUNTIF, HAVING, הבחנה בין סינון שורות לבין סינון קבוצות.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור לאחר סינון התקופה | הזמנה | `customer_id`, `amount`, `order_date` |
| סיכום לקוח | לקוח | `customer_id`, `order_count`, `large_order_count` |
| פלט לאחר סינון קבוצות | לקוח עם לפחות שלוש הזמנות גדולות | `customer_id`, `order_count`, `large_order_count` |

```sql
SELECT customer_id, COUNT(*) AS order_count,
  COUNTIF(amount >= 1000) AS large_order_count
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
GROUP BY customer_id
HAVING COUNTIF(amount >= 1000) >= 3;
```

**דגשים:** סינון השנה באמצעות WHERE קובע אילו הזמנות משתתפות בחישוב. COUNTIF סופר את ההזמנות הגדולות בכל קבוצת לקוח בלי להוציא את יתר ההזמנות מהחישוב של COUNT(*). HAVING מסנן קבוצות לפי תוצאת הספירה המותנית. הוספת תנאי הסכום ל־WHERE הייתה גורמת למספר כלל ההזמנות להיות זהה למספר ההזמנות הגדולות, בניגוד לדרישה. אין צורך באגרגציה נוספת: התוצאה נשארת ברמת לקוח.

**הקשר לתרגול:** בשאלות 8–9 סיננו קבוצות לפי מדדים רגילים; בשאלות 10–16 למדנו לחשב מדדים מותנים. כאן משלבים את שתי המיומנויות באותה רמת פירוט.

### שאלה 18 — הכנסה לפי ערוץ

**דפוס מרכזי:** אגרגציה מקובצת.

**מיומנויות נלוות:** JOIN רבים־לאחד.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור לאחר חיבור | הזמנה | `channel`, `amount` |
| פלט | ערוץ | `channel`, `revenue` |

```sql
SELECT c.channel, SUM(o.amount) AS revenue
FROM `interview_shop_clean.orders` AS o
JOIN `interview_shop_clean.customers` AS c USING (customer_id)
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
GROUP BY c.channel;
```

**דגשים:** JOIN כשלעצמו אינו אגרגציה נוספת.

### שאלה 19 — יחידות שנרכשו לפי לקוח

**דפוס מרכזי:** אגרגציה מקובצת לאחר JOIN היוצר התנפחות שאינה פוגעת במדד.

**מיומנויות נלוות:** 1:N, גרעין שורת פריט, SUM.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| לאחר חיבור | שורת פריט בהזמנה | `order_id`, `customer_id`, `quantity` |
| פלט | לקוח | `customer_id`, `units` |

```sql
SELECT o.customer_id, SUM(i.quantity) AS units
FROM `interview_shop_clean.orders` AS o
JOIN `interview_shop_clean.order_items` AS i USING (order_id)
WHERE o.order_date >= DATE '2025-01-01' AND o.order_date < DATE '2026-01-01'
GROUP BY o.customer_id;
```

**דגשים:** בטבלת orders שורה אחת להזמנה; בחיבור לפריטים היא משוכפלת כמספר שורות הפריט. אולם quantity שייך לצד הרבים, וכל שורת פריט נשארת מופע אחד אם order_id ייחודי ב־orders. לכן SUM(quantity) תקין ללא קיבוץ מקדים. בהמחשה: הזמנה עם שתי שורות פריט בכמויות 2 ו־3 תורמת 5 יחידות, ולא שתי הזמנות.

### שאלה 20 — מספר הזמנות המכילות פריטים

**דפוס מרכזי:** אגרגציה מקובצת עם ספירה ייחודית לאחר JOIN.

**מיומנויות נלוות:** COUNT DISTINCT, 1:N.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| לאחר חיבור | שורת פריט בהזמנה | `order_id`, `customer_id` |
| פלט | לקוח | `customer_id`, `order_count` |

```sql
SELECT o.customer_id, COUNT(DISTINCT o.order_id) AS order_count
FROM `interview_shop_clean.orders` AS o
JOIN `interview_shop_clean.order_items` AS i USING (order_id)
WHERE o.order_date >= DATE '2025-01-01' AND o.order_date < DATE '2026-01-01'
GROUP BY o.customer_id;
```

**דגשים:** סופרים הזמנות ולא שורות פריט. COUNT(*) או COUNT(o.order_id) היו סופרים כל מופע של הזמנה לאחר החיבור. COUNT DISTINCT מבטל את שכפול המזהה בלי לשנות את גרעין החיבור. לדוגמה, הזמנה 101 עם שני פריטים והזמנה 102 עם פריט אחד יניבו שלוש שורות, אך שתי הזמנות ייחודיות. גם סינון לפי קיום פריט ללא JOIN הוא פתרון תקין; כאן מתרגלים ספירה ייחודית לאחר חיבור.

### שאלה 21 — סכום הזמנה וכמות יחידות

**דפוס מרכזי:** אגרגציה ברמת הזמנה לאחר JOIN — שחזור ערך קבוע.

**מיומנויות נלוות:** MAX או MIN על מדד קבוע בקבוצה, SUM.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| לאחר חיבור | שורת פריט בהזמנה | `order_id`, `amount`, `quantity` |
| פלט | הזמנה | `order_id`, `order_revenue`, `units` |

```sql
SELECT o.order_id, MAX(o.amount) AS order_revenue,
  SUM(i.quantity) AS units
FROM `interview_shop_clean.orders` AS o
JOIN `interview_shop_clean.order_items` AS i USING (order_id)
WHERE o.order_date >= DATE '2025-01-01' AND o.order_date < DATE '2026-01-01'
GROUP BY o.order_id;
```

**דגשים:** amount שייך להזמנה ולכן ערכו זהה בכל שורות הפריט של אותה הזמנה. MAX או MIN מחזירים את הערך הקבוע בקבוצת order_id, ואילו SUM(quantity) סוכם את כל היחידות. לדוגמה, אם סכום הזמנה הוא 100 וכמויות הפריטים הן 2 ו־3, הפלט הוא 100 ו־5; SUM(amount) היה מחזיר 200. MAX אינו פתרון לסכום הכנסות ברמת לקוח, שבה עשויות להיות כמה הזמנות בסכומים שונים. לפני שימוש בכלל הזה צריך לוודא שהערך באמת קבוע בקבוצה.

### שאלה 22 — הזמנות לפי ערוץ גיוס

**דפוס מרכזי:** אגרגציה מקובצת ומותנית.

**מיומנויות נלוות:** JOIN רבים־לאחד, COUNTIF.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור לאחר חיבור | הזמנה | `channel`, `amount` |
| פלט | ערוץ | `channel`, `large_orders`, `small_orders` |

```sql
SELECT c.channel, COUNTIF(o.amount >= 1000) AS large_orders,
  COUNTIF(o.amount < 1000) AS small_orders
FROM `interview_shop_clean.orders` AS o
JOIN `interview_shop_clean.customers` AS c USING (customer_id)
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
GROUP BY c.channel;
```

**דגשים:** החיבור ללקוחות מצמיד ערוץ ללא הכפלת הזמנות.

### שאלה 23 — יחידות לפי קטגוריה

**דפוס מרכזי:** אגרגציה מקובצת ומותנית.

**מיומנויות נלוות:** JOIN רבים־לאחד, SUM IF.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור לאחר חיבור | שורת פריט | `category`, `quantity` |
| פלט | קטגוריה | `category`, `bulk_units`, `other_units` |

```sql
SELECT p.category, SUM(IF(i.quantity >= 3, i.quantity, 0)) AS bulk_units,
  SUM(IF(i.quantity < 3, i.quantity, 0)) AS other_units
FROM `interview_shop_clean.order_items` AS i
JOIN `interview_shop_clean.products` AS p USING (product_id)
GROUP BY p.category;
```

**דגשים:** מדרגת הכמות מתייחסת לשורת הפריט ולא לסך מכירות המוצר.

### שאלה 24 — הזמנות לפי מחיר יחידה

**דפוס מרכזי:** ספירה ייחודית מותנית לאחר התנפחות.

**מיומנויות נלוות:** LEFT JOIN, COUNT DISTINCT, CASE WHEN, תנאי מצד הרבים ומזהה מצד האחד.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| הזמנות 2025 | הזמנה | `order_id`, `customer_id` |
| לאחר חיבור לפריטים | שורת פריט או הזמנה ללא פריטים | `customer_id`, `order_id`, `unit_price` |
| פלט | לקוח שקנה | `customer_id`, `high_price_orders`, `low_price_orders` |

```sql
SELECT o.customer_id,
  COUNT(DISTINCT CASE WHEN i.unit_price >= 100 THEN o.order_id END) AS high_price_orders,
  COUNT(DISTINCT CASE WHEN i.unit_price < 100 THEN o.order_id END) AS low_price_orders
FROM `interview_shop_clean.orders` AS o
LEFT JOIN `interview_shop_clean.order_items` AS i USING (order_id)
WHERE o.order_date >= DATE '2025-01-01' AND o.order_date < DATE '2026-01-01'
GROUP BY o.customer_id;
```

**דגשים:** תנאי המחיר נבדק בשורת הפריט, אבל סופרים הזמנות ולא פריטים. אותה הזמנה עשויה להופיע בכמה שורות מתאימות; DISTINCT על מזהה ההזמנה מונע ספירה כפולה בתוך כל מדד. הזמנה עם פריטים בשתי המדרגות נספרת בשני המדדים. LEFT JOIN שומר גם קונים שאין להזמנותיהם פירוט פריטים; תנאי המחיר נשאר בתוך המדדים.

**בדיקת נכונות:** כל ספירה בנפרד אינה יכולה לעלות על מספר ההזמנות השונות של הלקוח בשנת 2025; סכום שתי הספירות עשוי לעלות עליו בגלל החפיפה.

**הקשר לתרגול:** כמו בשאלה 20, סופרים מזהה הזמנה שהתשכפל; הפעם רק אם שורת הפריט עומדת בתנאי. אין צורך באגרגציה מקדימה.

### שאלה 25 — קונים חוזרים

**דפוס מרכזי:** אגרגציה על אגרגציה.

**מיומנויות נלוות:** COUNT, קיבוץ, סינון תוצאה.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| customer_counts | לקוח | `customer_id`, `order_count` |
| פלט | כלל הקונים | `buyer_count` |

```sql
WITH customer_counts AS (
  SELECT customer_id, COUNT(*) AS order_count
  FROM `interview_shop_clean.orders`
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY customer_id
)
SELECT COUNTIF(order_count >= 4) AS buyer_count
FROM customer_counts;
```

**דגשים:** הקלט של הספירה הסופית הוא לקוח שמספר הזמנותיו כבר חושב.

**פתרון חלופי — שאילתת משנה ב־FROM**

```sql
SELECT COUNT(*) AS buyer_count
FROM (
  SELECT customer_id
  FROM `interview_shop_clean.orders`
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY customer_id
  HAVING COUNT(*) >= 4
) AS qualified_buyers;
```

**בחירת כלי:** כאן אפשר לסנן את הקבוצות כבר ב־HAVING ולספור את השורות שנותרו. ה־CTE המקורי נוח אם רוצים לשמור לכל לקוח גם את מספר ההזמנות; שתי החלופות מחזירות 0 אם אין קונים מתאימים.

### שאלה 26 — הוצאה שנתית ממוצעת לקונה

**דפוס מרכזי:** אגרגציה על אגרגציה.

**מיומנויות נלוות:** CTE, SUM ואז AVG.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| customer_totals | לקוח | `customer_id`, `total_spend` |
| פלט | כלל הקונים | `avg_customer_spend` |

```sql
WITH customer_totals AS (
  SELECT customer_id, SUM(amount) AS total_spend
  FROM `interview_shop_clean.orders`
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY customer_id
)
SELECT AVG(total_spend) AS avg_customer_spend
FROM customer_totals;
```

**דגשים:** כל קונה מקבל משקל שווה. כאן אפשר גם SUM(amount)/COUNT(DISTINCT customer_id); הדפוס הלוגי נשמר.

**פתרון חלופי — שאילתת משנה ב־FROM**

```sql
SELECT AVG(total_spend) AS avg_customer_spend
FROM (
  SELECT customer_id, SUM(amount) AS total_spend
  FROM `interview_shop_clean.orders`
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY customer_id
) AS customer_totals;
```

**בחירת כלי:** שאילתת משנה ב־FROM נוחה כאן משום שהתוצאה משמשת פעם אחת. CTE נותן שם ברור לרמת הלקוח ומקל לעקוב אחר שני שלבי החישוב.

### שאלה 27 — התפלגות תדירות רכישה

**דפוס מרכזי:** אגרגציה על אגרגציה.

**מיומנויות נלוות:** שני קיבוצים.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| customer_counts | לקוח | `customer_id`, `order_count` |
| פלט | מספר הזמנות | `order_count`, `buyer_count` |

```sql
WITH customer_counts AS (
  SELECT customer_id, COUNT(*) AS order_count
  FROM `interview_shop_clean.orders`
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY customer_id
)
SELECT order_count, COUNT(*) AS buyer_count
FROM customer_counts
GROUP BY order_count;
```

**דגשים:** העמודה order_count נוצרת בשלב הראשון והופכת למפתח קיבוץ בשני.

**פתרון חלופי — שאילתת משנה ב־FROM**

```sql
SELECT order_count, COUNT(*) AS buyer_count
FROM (
  SELECT customer_id, COUNT(*) AS order_count
  FROM `interview_shop_clean.orders`
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY customer_id
) AS customer_counts
GROUP BY order_count;
```

**בחירת כלי:** שתי הדרכים יוצרות תחילה שורה ללקוח ואחר כך שורה לכל מספר הזמנות. CTE מקל להבחין בין שני הקיבוצים; שאילתת משנה מתאימה כשהתוצאה הראשונה משמשת פעם אחת.

### שאלה 28 — פילוח קונים לפי הוצאה

**דפוס מרכזי:** אגרגציה על אגרגציה + מותנית.

**מיומנויות נלוות:** SUM, COUNTIF.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| customer_totals | לקוח | `customer_id`, `total_spend` |
| פלט | כלל הקונים | `high_buyers`, `low_buyers` |

```sql
WITH customer_totals AS (
  SELECT customer_id, SUM(amount) AS total_spend
  FROM `interview_shop_clean.orders`
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY customer_id
)
SELECT COUNTIF(total_spend >= 5000) AS high_buyers,
  COUNTIF(total_spend < 5000) AS low_buyers
FROM customer_totals;
```

**דגשים:** הסף חל על סך הוצאת הלקוח, לא על הזמנה בודדת.

**פתרון חלופי — שאילתת משנה ב־FROM**

```sql
SELECT COUNTIF(total_spend >= 5000) AS high_buyers,
  COUNTIF(total_spend < 5000) AS low_buyers
FROM (
  SELECT customer_id, SUM(amount) AS total_spend
  FROM `interview_shop_clean.orders`
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY customer_id
) AS customer_totals;
```

**בחירת כלי:** שאילתת משנה ב־FROM יוצרת את סך ההוצאה שעליו מופעלים שני התנאים. CTE נוח כאשר רוצים לבדוק או להרחיב את מדדי הלקוח.

### שאלה 29 — הכנסות ויחידות לפי לקוח

**דפוס מרכזי:** אגרגציה מקדימה להתאמת גרעין לפני JOIN.

**מיומנויות נלוות:** מניעת fan-out, קיבוץ לרמת הזמנה, CTE.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| order_units | הזמנה עם פריטים | `order_id`, `units` |
| לאחר חיבור | הזמנה שהושלמה ב־2025 עם פריטים | `customer_id`, `amount`, `units` |
| פלט | לקוח | `customer_id`, `revenue`, `units` |

```sql
WITH order_units AS (
  SELECT order_id, SUM(quantity) AS units
  FROM `interview_shop_clean.order_items`
  GROUP BY order_id
)
SELECT o.customer_id, SUM(o.amount) AS revenue,
  SUM(u.units) AS units
FROM `interview_shop_clean.orders` AS o
JOIN order_units AS u USING (order_id)
WHERE o.order_date >= DATE '2025-01-01' AND o.order_date < DATE '2026-01-01'
GROUP BY o.customer_id;
```

**דגשים:** חיבור גולמי לפריטים מכפיל את סכום ההזמנה. SUM(DISTINCT amount) אינו פתרון: שני סכומי הזמנה שווים יכולים להשתייך להזמנות שונות. הקיבוץ המקדים הופך את הפריטים לשורה אחת להזמנה, ולכן החיבור שומר על הגרעין הדרוש לשני המדדים. אפשר גם לקבץ לאחר החיבור לרמת הזמנה ורק אז לסכום ללקוח.

**המחשה של תוצאת הביניים (לא נתוני אמת)**

| order_id | units | amount לאחר החיבור | customer_id |
|---:|---:|---:|---:|
| 101 | 5 | 100 | 1 |
| 102 | 1 | 100 | 1 |

ההכנסה הנכונה היא 200 והכמות 6. בחיבור גולמי שבו להזמנה 101 שתי שורות פריט, SUM(amount) היה מחזיר 300, ו־SUM(DISTINCT amount) היה מחזיר 100.

**פתרון חלופי — קיבוץ לאחר החיבור באמצעות שאילתת משנה**

```sql
SELECT customer_id, SUM(order_revenue) AS revenue, SUM(units) AS units
FROM (
  SELECT o.customer_id, o.order_id, MAX(o.amount) AS order_revenue,
    SUM(i.quantity) AS units
  FROM `interview_shop_clean.orders` AS o
  JOIN `interview_shop_clean.order_items` AS i USING (order_id)
  WHERE o.order_date >= DATE '2025-01-01' AND o.order_date < DATE '2026-01-01'
  GROUP BY o.customer_id, o.order_id
) AS order_detail
GROUP BY customer_id;
```

**בחירת כלי:** כאן MAX פועל בתוך קבוצה של הזמנה אחת, לא לקוח. שתי הדרכים מחזירות שורה לכל הזמנה לפני הסכימה ללקוח. הפתרון הראשון מונע את ההתנפחות מראש, והשני משחזר את הגרעין לאחר החיבור. זה אינו יתרון ביצועים מובטח; יש לבדוק את תוכנית הביצוע כשנדרש.

### שאלה 30 — יחידות וניסיונות תשלום להזמנה

**דפוס מרכזי:** התאמת גרעין של כמה מקורות מרובי רשומות ושימור אוכלוסייה.

**מיומנויות נלוות:** fan trap, שני סיכומים עצמאיים, LEFT JOIN.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| order_units | הזמנה שיש לה פריטים | `order_id`, `units` |
| order_attempts | הזמנה שיש לה ניסיונות תשלום משויכים | `order_id`, `attempt_count` |
| פלט לאחר שני חיבורים | כל הזמנה שהושלמה בשנת 2025 | `order_id`, `units`, `attempt_count` |

```sql
WITH order_units AS (
  SELECT order_id, SUM(quantity) AS units
  FROM `interview_shop_clean.order_items`
  GROUP BY order_id
), order_attempts AS (
  SELECT order_id, COUNT(*) AS attempt_count
  FROM `interview_shop_clean.payments`
  WHERE order_id IS NOT NULL
  GROUP BY order_id
)
SELECT o.order_id, COALESCE(u.units, 0) AS units,
  COALESCE(a.attempt_count, 0) AS attempt_count
FROM `interview_shop_clean.orders` AS o
LEFT JOIN order_units AS u USING (order_id)
LEFT JOIN order_attempts AS a USING (order_id)
WHERE o.order_date >= DATE '2025-01-01' AND o.order_date < DATE '2026-01-01';
```

**דגשים:** חיבור גולמי של שני המקורות המרובים לאותה הזמנה יוצר מכפלה בין הפריטים לניסיונות. הקיבוץ הנפרד לכל order_id מבטיח לכל צד לכל היותר שורה להזמנה. LEFT JOIN שומר גם הזמנות שחסר להן מקור אחד או שניים. COALESCE משמש כאן כדי לייצג חוסר פעילות כאפס בהתאם לדרישה העסקית, לא כתרגיל עצמאי בטיפול ב־NULL. אין לסנן attempted_at לפי השנה: השנה מתייחסת להזמנה, וכל ניסיון המשויך אליה נכלל. ניסיון עם order_id חסר אינו מיוחס להזמנה.

**המחשה של תוצאות ביניים (לא נתוני אמת)**

| order_id | units לאחר סיכום פריטים | attempt_count לאחר סיכום תשלומים | units בפלט | attempt_count בפלט |
|---:|---:|---:|---:|---:|
| 101 | 5 | 2 | 5 | 2 |
| 102 | 1 | חסר | 1 | 0 |
| 103 | חסר | 1 | 0 | 1 |
| 104 | חסר | חסר | 0 | 0 |

למשל להזמנה 101 עם שתי שורות פריט בכמויות 2 ו־3 ושני ניסיונות תשלום, חיבור גולמי מייצר ארבע שורות; סכימת הכמות הייתה מחזירה 10 וספירה רגילה של הניסיונות הייתה מחזירה 4.

**פתרון חלופי — שאילתות משנה ב־JOIN**

```sql
SELECT o.order_id, COALESCE(u.units, 0) AS units,
  COALESCE(a.attempt_count, 0) AS attempt_count
FROM `interview_shop_clean.orders` AS o
LEFT JOIN (
  SELECT order_id, SUM(quantity) AS units
  FROM `interview_shop_clean.order_items`
  GROUP BY order_id
) AS u USING (order_id)
LEFT JOIN (
  SELECT order_id, COUNT(*) AS attempt_count
  FROM `interview_shop_clean.payments`
  WHERE order_id IS NOT NULL
  GROUP BY order_id
) AS a USING (order_id)
WHERE o.order_date >= DATE '2025-01-01' AND o.order_date < DATE '2026-01-01';
```

**בחירת כלי:** CTE מאפשר להציג ולבחון כל סיכום בנפרד. שאילתות משנה מציגות את הסיכום סמוך לחיבור שמשתמש בו. שתי החלופות שומרות בדיוק על אותה אוכלוסיית הזמנות.

### שאלה 31 — הוצאה על הזמנות עם פריטים יקרים

**דפוס מרכזי:** סכימה מותנית של מדד מצד האחד לאחר התאמת רמת הפירוט.

**מיומנויות נלוות:** CTE, קיבוץ לפי הזמנה, דגל התאמה, LEFT JOIN, SUM, CASE WHEN.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| item_flags | הזמנה עם פירוט פריטים | `order_id`, `has_high_price_item` |
| לאחר חיבור להזמנות בשנת 2025 | הזמנה | `customer_id`, `order_id`, `amount`, `has_high_price_item` |
| פלט | לקוח שקנה | `customer_id`, `total_spend`, `qualified_spend` |

```sql
WITH item_flags AS (
  SELECT order_id,
    COUNTIF(unit_price >= 100) > 0 AS has_high_price_item
  FROM `interview_shop_clean.order_items`
  GROUP BY order_id
)
SELECT o.customer_id,
  SUM(o.amount) AS total_spend,
  SUM(CASE WHEN f.has_high_price_item THEN o.amount ELSE 0 END) AS qualified_spend
FROM `interview_shop_clean.orders` AS o
LEFT JOIN item_flags AS f USING (order_id)
WHERE o.order_date >= DATE '2025-01-01' AND o.order_date < DATE '2026-01-01'
GROUP BY o.customer_id;
```

**דגשים:** התנאי נמצא בטבלת הפריטים, הסכום בטבלת ההזמנות. בחיבור הישיר סכום ההזמנה היה משוכפל פעם לכל פריט מתאים. יוצרים דגל אחד לכל הזמנה, ואז מחברים בלי לשכפל את הסכום. גם הזמנה ללא פריטים נשמרת במדד הכולל, אך לא תורמת למדד המותנה. SUM(DISTINCT amount) אינו פתרון: הזמנות שונות עשויות להסתכם באותו סכום.

**בדיקת נכונות:** סכום total_spend לכלל הלקוחות צריך להתאים לסך ההכנסות מהזמנות 2025 במקור. במדד המותנה יש לכלול את מלוא סכום כל הזמנה מתאימה פעם אחת.

**פתרון חלופי — שאילתת משנה ב־FROM**

```sql
SELECT o.customer_id,
  SUM(o.amount) AS total_spend,
  SUM(CASE WHEN f.has_high_price_item THEN o.amount ELSE 0 END) AS qualified_spend
FROM `interview_shop_clean.orders` AS o
LEFT JOIN (
  SELECT order_id,
    COUNTIF(unit_price >= 100) > 0 AS has_high_price_item
  FROM `interview_shop_clean.order_items`
  GROUP BY order_id
) AS f USING (order_id)
WHERE o.order_date >= DATE '2025-01-01' AND o.order_date < DATE '2026-01-01'
GROUP BY o.customer_id;
```

**בחירת כלי:** שני המימושים מייצרים אותה רמת פירוט. אפשר גם לבטא את בדיקת הקיום באמצעות EXISTS; כאן מטרת התרגיל היא התאמת רמת הפירוט לפני החיבור.

**הקשר לתרגול:** בשאלה 24 ספרנו מזהים ייחודיים לאחר חיבור. כאן סוכמים סכומים מלאים של הזמנות, ולכן DISTINCT על המזהה בתוך COUNT כבר אינו מספיק. האגרגציה המקדימה מונעת התנפחות וגם מרכזת את התנאי ברמת ההזמנה.

### שאלה 32 — יחידות ותוצאות תשלום להזמנה

**דפוס מרכזי:** אגרגציה מותנית בחיבור כמה מקורות מרובי רשומות.

**מיומנויות נלוות:** אגרגציה מקדימה, COUNTIF, SUM, LEFT JOIN, COALESCE.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| items_per_order | הזמנה עם פריטים | `order_id`, `total_units` |
| payments_per_order | הזמנה עם ניסיונות תשלום משויכים | `order_id`, `successful_attempts`, `failed_attempts` |
| פלט לאחר חיבור | הזמנה משנת 2025 | `order_id`, `total_units`, `successful_attempts`, `failed_attempts` |

```sql
WITH items_per_order AS (
  SELECT order_id, SUM(quantity) AS total_units
  FROM `interview_shop_clean.order_items`
  GROUP BY order_id
),
payments_per_order AS (
  SELECT order_id,
    COUNTIF(status = 'success') AS successful_attempts,
    COUNTIF(status = 'failed') AS failed_attempts
  FROM `interview_shop_clean.payments`
  WHERE order_id IS NOT NULL
  GROUP BY order_id
)
SELECT o.order_id,
  COALESCE(i.total_units, 0) AS total_units,
  COALESCE(p.successful_attempts, 0) AS successful_attempts,
  COALESCE(p.failed_attempts, 0) AS failed_attempts
FROM `interview_shop_clean.orders` AS o
LEFT JOIN items_per_order AS i USING (order_id)
LEFT JOIN payments_per_order AS p USING (order_id)
WHERE o.order_date >= DATE '2025-01-01' AND o.order_date < DATE '2026-01-01';
```

**דגשים:** חיבור פריטים וניסיונות תשלום ישירות לפי הזמנה עלול להכפיל את שני המקורות זה ביחס לזה. COUNTIF אינו מגן מפני השכפול. מחשבים כל מקור בנפרד ברמת הזמנה, ואז מחברים כדי לשמור שורה אחת להזמנה. לא מסננים attempted_at, מפני שהתקופה מתייחסת להזמנה.

**בדיקת נכונות:** מספר שורות הפלט שווה למספר הזמנות 2025. סכום היחידות ושתי ספירות התשלום צריכים להתאים לחישובים הנפרדים על פריטים ועל תשלומים המשויכים לאותה אוכלוסיית הזמנות.

**פתרון חלופי — שאילתות משנה ב־FROM**

```sql
SELECT o.order_id,
  COALESCE(i.total_units, 0) AS total_units,
  COALESCE(p.successful_attempts, 0) AS successful_attempts,
  COALESCE(p.failed_attempts, 0) AS failed_attempts
FROM `interview_shop_clean.orders` AS o
LEFT JOIN (
  SELECT order_id, SUM(quantity) AS total_units
  FROM `interview_shop_clean.order_items`
  GROUP BY order_id
) AS i USING (order_id)
LEFT JOIN (
  SELECT order_id,
    COUNTIF(status = 'success') AS successful_attempts,
    COUNTIF(status = 'failed') AS failed_attempts
  FROM `interview_shop_clean.payments`
  WHERE order_id IS NOT NULL
  GROUP BY order_id
) AS p USING (order_id)
WHERE o.order_date >= DATE '2025-01-01' AND o.order_date < DATE '2026-01-01';
```

**בחירת כלי:** CTE מאפשר לבדוק את שני הסיכומים בנפרד; שאילתות משנה שקולות כאן. אפשר גם לספור מזהי ניסיונות ייחודיים מותנים לאחר חיבור, אך זה לבדו אינו מתקן את סכימת היחידות.

**הקשר לתרגול:** בשאלה 30 ספרנו את כל ניסיונות התשלום. כאן מחלקים אותם למדדים מותנים בתוך אותו סיכום מוקדם. כאן ה־CTE משמש לתיקון מבנה הנתונים, בניגוד לשאלות 25–28 שבהן החישוב השני נדרש מהגדרת המדד עצמו.

### שאלה 33 — הזמנות מול הממוצע

**דפוס מרכזי:** אגרגציה התלויה במדד אגרגטיבי כללי (מקרה סמוך לאגרגציה על אגרגציה).

**מיומנויות נלוות:** שאילתת משנה סקלארית, COUNT.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| benchmark | כלל הזמנות השנה | `avg_amount` |
| מקור לספירה | הזמנה | `amount מול avg_amount` |
| פלט | כלל התקופה | `above_avg_orders` |

```sql
SELECT COUNT(*) AS above_avg_orders
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  AND amount > (SELECT AVG(amount)
                FROM `interview_shop_clean.orders`
                WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01');
```

**דגשים:** אין GROUP BY בשלב הראשון: תלות יכולה להיות גם במדד כללי. התנאי אינו זמין בשורה לבדה.

**פתרון חלופי — CTE עם מדד סקלארי**

```sql
WITH benchmark AS (
  SELECT AVG(amount) AS avg_amount
  FROM `interview_shop_clean.orders`
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
)
SELECT COUNT(*) AS above_avg_orders
FROM `interview_shop_clean.orders` AS o
CROSS JOIN benchmark AS b
WHERE o.order_date >= DATE '2025-01-01' AND o.order_date < DATE '2026-01-01'
  AND o.amount > b.avg_amount;
```

**בחירת כלי:** שאילתת משנה סקלארית היא דרך קומפקטית להשוות לסף יחיד. CTE מציג בנפרד את אוכלוסיית חישוב הממוצע ואת הספירה. ה־CROSS JOIN בטוח כאן משום שאגרגציה כללית ללא GROUP BY מחזירה שורה אחת, גם אם אין נתונים.

### שאלה 34 — הוצאה ממוצעת לקונה לפי ערוץ

**דפוס מרכזי:** אגרגציה על אגרגציה + מקובצת.

**מיומנויות נלוות:** JOIN, שני קיבוצים.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| customer_totals | לקוח | `customer_id`, `channel`, `total_spend` |
| פלט | ערוץ | `channel`, `avg_customer_spend` |

```sql
WITH customer_totals AS (
  SELECT o.customer_id, c.channel, SUM(o.amount) AS total_spend
  FROM `interview_shop_clean.orders` AS o
  JOIN `interview_shop_clean.customers` AS c USING (customer_id)
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY o.customer_id, c.channel
)
SELECT channel, AVG(total_spend) AS avg_customer_spend
FROM customer_totals
GROUP BY channel;
```

**דגשים:** ממוצע להזמנה לפי ערוץ היה משקלל קונים לפי מספר הזמנותיהם.

**פתרון חלופי — שאילתת משנה ב־FROM**

```sql
SELECT channel, AVG(total_spend) AS avg_customer_spend
FROM (
  SELECT o.customer_id, c.channel, SUM(o.amount) AS total_spend
  FROM `interview_shop_clean.orders` AS o
  JOIN `interview_shop_clean.customers` AS c USING (customer_id)
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY o.customer_id, c.channel
) AS customer_totals
GROUP BY channel;
```

**בחירת כלי:** שאילתת המשנה משמשת פעם אחת ומבודדת את רמת הלקוח. CTE נותן שם לתוצאת החיבור והסיכום, ולכן נוח לקריאה כשמצטרפים עוד מדדים.

### שאלה 35 — מדרגות הוצאה לפי ערוץ

**דפוס מרכזי:** אגרגציה על אגרגציה + מקובצת ומותנית.

**מיומנויות נלוות:** JOIN, SUM, COUNTIF.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| customer_totals | לקוח | `customer_id`, `channel`, `total_spend` |
| פלט | ערוץ | `channel`, `high_buyers`, `low_buyers` |

```sql
WITH customer_totals AS (
  SELECT o.customer_id, c.channel, SUM(o.amount) AS total_spend
  FROM `interview_shop_clean.orders` AS o
  JOIN `interview_shop_clean.customers` AS c USING (customer_id)
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY o.customer_id, c.channel
)
SELECT channel, COUNTIF(total_spend >= 5000) AS high_buyers,
  COUNTIF(total_spend < 5000) AS low_buyers
FROM customer_totals
GROUP BY channel;
```

**דגשים:** התנאי נבדק ברמת לקוח, לא ברמת הזמנה.

**פתרון חלופי — שאילתת משנה ב־FROM**

```sql
SELECT channel, COUNTIF(total_spend >= 5000) AS high_buyers,
  COUNTIF(total_spend < 5000) AS low_buyers
FROM (
  SELECT o.customer_id, c.channel, SUM(o.amount) AS total_spend
  FROM `interview_shop_clean.orders` AS o
  JOIN `interview_shop_clean.customers` AS c USING (customer_id)
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY o.customer_id, c.channel
) AS customer_totals
GROUP BY channel;
```

**בחירת כלי:** שני המימושים שומרים על רמת לקוח בשלב הפנימי. CTE קריא יותר כאשר יש כמה מדדי לקוח; שאילתת המשנה שומרת את החישוב סמוך לשימוש בו.

### שאלה 36 — קונים מעל ממוצע הערוץ

**דפוס מרכזי:** אגרגציה על אגרגציה — שלוש רמות תלויות.

**מיומנויות נלוות:** CTE, מדד קבוצתי, JOIN, COUNTIF.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| customer_totals | לקוח | `customer_id`, `channel`, `total_spend` |
| channel_avg | ערוץ | `channel`, `avg_spend` |
| חיבור | לקוח | `channel`, `total_spend`, `avg_spend` |
| פלט | ערוץ | `channel`, `above_avg_buyers` |

```sql
WITH customer_totals AS (
  SELECT o.customer_id, c.channel, SUM(o.amount) AS total_spend
  FROM `interview_shop_clean.orders` AS o
  JOIN `interview_shop_clean.customers` AS c USING (customer_id)
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY o.customer_id, c.channel
), channel_avg AS (
  SELECT channel, AVG(total_spend) AS avg_spend
  FROM customer_totals GROUP BY channel
)
SELECT t.channel, COUNTIF(t.total_spend > a.avg_spend) AS above_avg_buyers
FROM customer_totals AS t
JOIN channel_avg AS a ON t.channel IS NOT DISTINCT FROM a.channel
GROUP BY t.channel;
```

**דגשים:** הממוצע מחושב על כל הקונים בערוץ לפני הספירה. שוויון לסף לא נכלל.

**פתרון חלופי — שאילתות משנה מקוננות ב־FROM וב־JOIN**

```sql
SELECT t.channel, COUNTIF(t.total_spend > a.avg_spend) AS above_avg_buyers
FROM (
  SELECT o.customer_id, c.channel, SUM(o.amount) AS total_spend
  FROM `interview_shop_clean.orders` AS o
  JOIN `interview_shop_clean.customers` AS c USING (customer_id)
  WHERE o.order_date >= DATE '2025-01-01' AND o.order_date < DATE '2026-01-01'
  GROUP BY o.customer_id, c.channel
) AS t
JOIN (
  SELECT channel, AVG(total_spend) AS avg_spend
  FROM (
    SELECT o.customer_id, c.channel, SUM(o.amount) AS total_spend
    FROM `interview_shop_clean.orders` AS o
    JOIN `interview_shop_clean.customers` AS c USING (customer_id)
    WHERE o.order_date >= DATE '2025-01-01' AND o.order_date < DATE '2026-01-01'
    GROUP BY o.customer_id, c.channel
  ) AS customer_totals
  GROUP BY channel
) AS a ON t.channel IS NOT DISTINCT FROM a.channel
GROUP BY t.channel;
```

**בחירת כלי:** כאן CTE עדיף בדרך כלל לקריאות ולתחזוקה: חישוב סך ההוצאה ללקוח נכתב פעם אחת ומשמש בשני מקומות. בפתרון המבוסס רק על שאילתות משנה החישוב מופיע פעמיים. זו אינה הבטחה ליתרון ביצועים; CTE ב־BigQuery אינו מבטיח שמירת תוצאת ביניים או חישוב יחיד בפועל.

### שאלה 37 — הזמנות מרובות יחידות והכנסותיהן

**דפוס מרכזי:** אגרגציה על אגרגציה.

**מיומנויות נלוות:** קיבוץ פריטים לפני JOIN, מניעת fan-out.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| order_units | הזמנה | `order_id`, `units` |
| חיבור | הזמנה | `amount`, `units` |
| פלט | כלל התקופה | `order_count`, `revenue` |

```sql
WITH order_units AS (
  SELECT order_id, SUM(quantity) AS units
  FROM `interview_shop_clean.order_items`
  GROUP BY order_id
)
SELECT COUNT(*) AS order_count, COALESCE(SUM(o.amount), 0) AS revenue
FROM `interview_shop_clean.orders` AS o
JOIN order_units AS u USING (order_id)
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01' AND u.units >= 5;
```

**דגשים:** סכום ההזמנה לא ניתן לסכימה אחרי חיבור גולמי לשורות פריטים.

**פתרון חלופי — שאילתת משנה ב־FROM**

```sql
SELECT COUNT(*) AS order_count, COALESCE(SUM(o.amount), 0) AS revenue
FROM `interview_shop_clean.orders` AS o
JOIN (
  SELECT order_id, SUM(quantity) AS units
  FROM `interview_shop_clean.order_items`
  GROUP BY order_id
) AS u USING (order_id)
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01' AND u.units >= 5;
```

**בחירת כלי:** שאילתת המשנה מבטיחה שורה אחת להזמנה לפני החיבור, בדיוק כמו ה־CTE. CTE נוח כדי לזהות את הקיבוץ המקדים ולבדוק את מניעת הכפלת ההכנסה.

### שאלה 38 — לקוחות ללא רכישה מול לקוחות קונים

**דפוס מרכזי:** בדיקת קיום + אגרגציה מקובצת ומותנית.

**מיומנויות נלוות:** LEFT JOIN, שימור אוכלוסייה, COUNTIF.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| customer_orders | לקוח שקנה | `customer_id`, `order_count` |
| חיבור | כל לקוח | `channel`, `order_count (NULL אם אין הזמנה)` |
| פלט | ערוץ | `channel`, `buyers`, `non_buyers` |

```sql
WITH customer_orders AS (
  SELECT customer_id, COUNT(*) AS order_count
  FROM `interview_shop_clean.orders`
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY customer_id
)
SELECT c.channel, COUNTIF(o.order_count IS NOT NULL) AS buyers,
  COUNTIF(o.order_count IS NULL) AS non_buyers
FROM `interview_shop_clean.customers` AS c
LEFT JOIN customer_orders AS o USING (customer_id)
GROUP BY c.channel;
```

**דגשים:** אפשר גם DISTINCT של קונים או EXISTS. זו שאלת קיום בשילוב אגרגציה, לא בהכרח אגרגציה על אגרגציה. שומרים לקוחות ללא הזמנות. אחרי LEFT JOIN, COUNT(*) סופר גם את שורת הלקוח שלא נמצאה לו התאמה. COUNT של עמודה מהצד הימני שערכה NULL במקרה כזה אינו סופר אותה. כאן שורה אחת לכל לקוח מובטחת על ידי הקיבוץ המקדים; בחיבור ישיר להזמנות לקוח יכול להופיע כמה פעמים.

**פתרון חלופי — שאילתת משנה מתואמת עם EXISTS**

```sql
SELECT channel, COUNTIF(is_buyer) AS buyers,
  COUNTIF(NOT is_buyer) AS non_buyers
FROM (
  SELECT c.customer_id, c.channel,
    EXISTS (
      SELECT 1
      FROM `interview_shop_clean.orders` AS o
      WHERE o.customer_id = c.customer_id
        AND o.order_date >= DATE '2025-01-01'
        AND o.order_date < DATE '2026-01-01'
    ) AS is_buyer
  FROM `interview_shop_clean.customers` AS c
) AS customer_flags
GROUP BY channel;
```

**בחירת כלי:** EXISTS מתאים במיוחד כי צריך לדעת האם הלקוח קנה, ולא כמה הזמנות ביצע. הוא מחזיר TRUE או FALSE לכל לקוח בלי להכפיל את שורות הלקוחות. ה־CTE המקורי עם LEFT JOIN מועיל אם רוצים לשמור גם את מספר ההזמנות לכל לקוח.

## תרגול עצמאי משולב

### שאלה 39 — היקף רכישות יקרות

**דפוס מרכזי:** אגרגציה רגילה.

**מיומנויות נלוות:** WHERE, COUNT.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | הזמנה | `amount`, `order_date` |
| פלט | כלל התקופה | `order_count` |

```sql
SELECT COUNT(*) AS order_count
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  AND amount >= 2000;
```

**דגשים:** COUNTIF הוא חלופה תקינה; תנאי על שורה בודדת אינו יוצר שלב אגרגציה נוסף.

### שאלה 40 — מספר קונים בעלי הוצאה גבוהה

**דפוס מרכזי:** אגרגציה על אגרגציה.

**מיומנויות נלוות:** SUM, COUNTIF.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| customer_totals | לקוח | `customer_id`, `total_spend` |
| פלט | כלל הקונים | `buyer_count` |

```sql
WITH customer_totals AS (
  SELECT customer_id, SUM(amount) AS total_spend
  FROM `interview_shop_clean.orders`
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY customer_id
)
SELECT COUNTIF(total_spend >= 2000) AS buyer_count
FROM customer_totals;
```

**דגשים:** אותו סף כמו בשאלה הקודמת, אבל יחידת הבדיקה היא לקוח.

**פתרון חלופי — שאילתת משנה ב־FROM**

```sql
SELECT COUNT(*) AS buyer_count
FROM (
  SELECT customer_id
  FROM `interview_shop_clean.orders`
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY customer_id
  HAVING SUM(amount) >= 2000
) AS qualified_buyers;
```

**בחירת כלי:** HAVING מסנן את הקונים לאחר סיכום הוצאותיהם. ה־CTE המקורי משאיר את כל הקונים עד הספירה ולכן נוח להרחבה למדדים נוספים; שתי החלופות מחזירות 0 כשאין קונים מתאימים.

### שאלה 41 — היקף פעילות תשלומים חודשי

**דפוס מרכזי:** אגרגציה מקובצת ומותנית.

**מיומנויות נלוות:** DATE_TRUNC, SAFE_DIVIDE.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | ניסיון תשלום | `attempted_at`, `status` |
| פלט | חודש | `month`, `attempts`, `failure_pct` |

```sql
SELECT DATE_TRUNC(DATE(attempted_at), MONTH) AS month,
  COUNT(*) AS attempts,
  100 * SAFE_DIVIDE(COUNTIF(status = 'failed'), COUNT(*)) AS failure_pct
FROM `interview_shop_clean.payments`
WHERE attempted_at >= TIMESTAMP '2025-01-01 00:00:00+00' AND attempted_at < TIMESTAMP '2026-01-01 00:00:00+00'
GROUP BY month;
```

**דגשים:** תאריך המרה ל־DATE לפי UTC; אין סינון של שורות failed לפני חישוב המכנה.

### שאלה 42 — השוואת שווי בין שנים

**דפוס מרכזי:** אגרגציה התלויה במדד אגרגטיבי כללי (מקרה סמוך לאגרגציה על אגרגציה).

**מיומנויות נלוות:** שאילתת משנה, אוכלוסיות זמן נפרדות.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| benchmark | כלל הזמנות 2024 | `avg_amount` |
| מקור לספירה | הזמנה ב־2025 | `amount מול avg_amount` |
| פלט | כלל 2025 | `order_count` |

```sql
SELECT COUNT(*) AS order_count
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  AND amount > (
    SELECT AVG(amount) FROM `interview_shop_clean.orders`
    WHERE order_date >= DATE '2024-01-01' AND order_date < DATE '2025-01-01'
  );
```

**דגשים:** היקף החישוב הפנימי והחיצוני שונה. אין צורך בקיבוץ.

**פתרון חלופי — CTE עם מדד סקלארי**

```sql
WITH benchmark AS (
  SELECT AVG(amount) AS avg_amount
  FROM `interview_shop_clean.orders`
  WHERE order_date >= DATE '2024-01-01' AND order_date < DATE '2025-01-01'
)
SELECT COUNT(*) AS order_count
FROM `interview_shop_clean.orders` AS o
CROSS JOIN benchmark AS b
WHERE o.order_date >= DATE '2025-01-01' AND o.order_date < DATE '2026-01-01'
  AND o.amount > b.avg_amount;
```

**בחירת כלי:** שאילתת משנה סקלארית נוחה להשוואה לסף יחיד. CTE מבליט את ההפרדה בין אוכלוסיית 2024 לבין אוכלוסיית 2025. ה־CROSS JOIN אינו מכפיל הזמנות: תוצאת הממוצע מחזירה שורה אחת, גם כשהממוצע NULL.

### שאלה 43 — תדירות ביקורים של לקוחות

**דפוס מרכזי:** אגרגציה על אגרגציה.

**מיומנויות נלוות:** שני קיבוצים, סינון אוכלוסייה.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| customer_visits | לקוח | `customer_id`, `visit_count` |
| פלט | מספר ביקורים | `visit_count`, `customer_count` |

```sql
WITH customer_visits AS (
  SELECT customer_id, COUNT(*) AS visit_count
  FROM `interview_shop_clean.visits`
  WHERE started_at >= TIMESTAMP '2025-01-01 00:00:00+00' AND started_at < TIMESTAMP '2026-01-01 00:00:00+00' AND is_bot = FALSE AND customer_id IS NOT NULL
  GROUP BY customer_id
)
SELECT visit_count, COUNT(*) AS customer_count
FROM customer_visits
GROUP BY visit_count;
```

**דגשים:** נמנעים מקבוצה מדומה של ביקורים עם מזהה לקוח חסר.

**פתרון חלופי — שאילתת משנה ב־FROM**

```sql
SELECT visit_count, COUNT(*) AS customer_count
FROM (
  SELECT customer_id, COUNT(*) AS visit_count
  FROM `interview_shop_clean.visits`
  WHERE started_at >= TIMESTAMP '2025-01-01 00:00:00+00' AND started_at < TIMESTAMP '2026-01-01 00:00:00+00' AND is_bot = FALSE AND customer_id IS NOT NULL
  GROUP BY customer_id
) AS customer_visits
GROUP BY visit_count;
```

**בחירת כלי:** שאילתת המשנה מספקת שורה אחת ללקוח; ה־CTE נוח להבחנה בין קיבוץ לפי לקוח לבין קיבוץ לפי מספר ביקורים.

### שאלה 44 — המרות לפי ערוץ

**דפוס מרכזי:** אגרגציה מקובצת ומותנית.

**מיומנויות נלוות:** JOIN, COUNTIF, SAFE_DIVIDE.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור לאחר חיבור | ביקור | `channel`, `order_id` |
| פלט | ערוץ | `channel`, `visits`, `conversions`, `conversion_pct` |

```sql
SELECT c.channel, COUNT(*) AS visits,
  COUNTIF(v.order_id IS NOT NULL) AS conversions,
  100 * SAFE_DIVIDE(COUNTIF(v.order_id IS NOT NULL), COUNT(*)) AS conversion_pct
FROM `interview_shop_clean.visits` AS v
JOIN `interview_shop_clean.customers` AS c USING (customer_id)
WHERE v.started_at >= TIMESTAMP '2025-01-01 00:00:00+00' AND v.started_at < TIMESTAMP '2026-01-01 00:00:00+00' AND v.is_bot = FALSE
GROUP BY c.channel;
```

**דגשים:** המכנה הוא ביקורים אנושיים, לא מספר לקוחות או הזמנות.

### שאלה 45 — מספר לקוחות ממוצע בחודש

**דפוס מרכזי:** אגרגציה על אגרגציה.

**מיומנויות נלוות:** DATE_TRUNC, COUNT DISTINCT, AVG.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| monthly_buyers | חודש | `month`, `buyer_count` |
| פלט | כלל החודשים הפעילים | `avg_monthly_buyers` |

```sql
WITH monthly_buyers AS (
  SELECT DATE_TRUNC(order_date, MONTH) AS month,
    COUNT(DISTINCT customer_id) AS buyer_count
  FROM `interview_shop_clean.orders`
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY month
)
SELECT AVG(buyer_count) AS avg_monthly_buyers
FROM monthly_buyers;
```

**דגשים:** לקוח עשוי להיספר בחודשים שונים; ספירה שנתית חלקי 12 אינה שקולה.

**פתרון חלופי — שאילתת משנה ב־FROM**

```sql
SELECT AVG(buyer_count) AS avg_monthly_buyers
FROM (
  SELECT DATE_TRUNC(order_date, MONTH) AS month,
    COUNT(DISTINCT customer_id) AS buyer_count
  FROM `interview_shop_clean.orders`
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY month
) AS monthly_buyers;
```

**בחירת כלי:** שאילתת המשנה מבטאת במפורש את הספירה החודשית שעליה מחושב ממוצע. CTE מקל לזהות את רמת החודש או להוסיף מדדים חודשיים.

### שאלה 46 — קונים פעילים ובעלי הוצאה גבוהה

**דפוס מרכזי:** אגרגציה על אגרגציה + מקובצת ומותנית.

**מיומנויות נלוות:** JOIN, COUNT, SUM, SAFE_DIVIDE.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| customer_metrics | לקוח | `customer_id`, `channel`, `order_count`, `total_spend` |
| פלט | ערוץ | `channel`, `buyers`, `qualified_pct` |

```sql
WITH customer_metrics AS (
  SELECT o.customer_id, c.channel, COUNT(*) AS order_count,
    SUM(o.amount) AS total_spend
  FROM `interview_shop_clean.orders` AS o
  JOIN `interview_shop_clean.customers` AS c USING (customer_id)
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY o.customer_id, c.channel
)
SELECT channel, COUNT(*) AS buyers,
  100 * SAFE_DIVIDE(COUNTIF(order_count >= 3 AND total_spend >= 5000), COUNT(*)) AS qualified_pct
FROM customer_metrics
GROUP BY channel;
```

**דגשים:** שני התנאים חלים על אותו לקוח; המכנה כולל את כל הקונים, לא רק מי שעומד בתנאים.

**פתרון חלופי — שאילתת משנה ב־FROM**

```sql
SELECT channel, COUNT(*) AS buyers,
  100 * SAFE_DIVIDE(COUNTIF(order_count >= 3 AND total_spend >= 5000), COUNT(*)) AS qualified_pct
FROM (
  SELECT o.customer_id, c.channel, COUNT(*) AS order_count,
    SUM(o.amount) AS total_spend
  FROM `interview_shop_clean.orders` AS o
  JOIN `interview_shop_clean.customers` AS c USING (customer_id)
  WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01'
  GROUP BY o.customer_id, c.channel
) AS customer_metrics
GROUP BY channel;
```

**בחירת כלי:** שאילתת המשנה מתאימה כאשר מדדי הלקוח משמשים פעם אחת. CTE מקל לקרוא, לבדוק ולהרחיב את מספר ההזמנות, סך ההוצאה והספירה הסופית.
