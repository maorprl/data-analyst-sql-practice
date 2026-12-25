# פתרונות — תרגול אגרגציות

**36 פתרונות · GoogleSQL (BigQuery) · גרסה 0.1**

מסמך מנחה בלבד. אין להציג את הדפוס, השלבים או הקוד לפני ניסיון עצמאי או בקשה מפורשת לפתרון. [מסמך השאלות](AGGREGATION-PRACTICE.md).

## מפת כיסוי

| שאלות | מוקד |
|---|---|
| 1–4 | אגרגציה רגילה (כולל DISTINCT) |
| 5–8 | אגרגציה מקובצת |
| 9–12 | אגרגציה מותנית |
| 13–16 | שילוב אגרגציה מקובצת ומותנית |
| 17–24 | אגרגציה על אגרגציה ותלויות בין אגרגציות |
| 25–36 | תרגול משולב, כולל חיבור מקורות ובדיקת קיום |

## נקודות עקרוניות

- קיבוץ ומותנות הם שני ממדים עצמאיים; הם יכולים להופיע יחד. כמה פונקציות אגרגציה באותה רמת פירוט אינן בהכרח שלבים תלויים.
- אם המדד שעליו בודקים תנאי או מבצעים חישוב נוסף אינו קיים ברמת שורת המקור, יש לברר כיצד לייצר אותו. אין להסיק מהיעדרו בלבד שנדרשת אגרגציה: ייתכן שנדרש JOIN, ביטוי ברמת שורה או בדיקת קיום.
- אגרגציה על אגרגציה: הקלט או ההכרעה של החישוב הבא תלויים בתוצאה של אגרגציה קודמת. במובן הצר, שלב חיצוני מאגד תוצאות של קבוצות קודמות. שאלות 21 ו־32 הן מקרים סמוכים של תלות במדד כללי, ושאלה 29 בודקת סינון קבוצה בלבד. שאלה 35 בודקת קיום לצד אגרגציה; מימוש אחד משתמש בקיבוץ מוקדם, אך אינו הכרחי.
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

### שאלה 2 — הכנסה שנתית

**דפוס מרכזי:** אגרגציה רגילה.

**מיומנויות נלוות:** SUM, סינון תאריך.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | הזמנה | `amount`, `order_date` |
| פלט | כלל התקופה | `revenue` |

```sql
SELECT SUM(amount) AS revenue
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01';
```

**דגשים:** הסכום כבר קיים ברמת ההזמנה; לא צריך פריטים.

### שאלה 3 — שווי הזמנה ממוצע

**דפוס מרכזי:** אגרגציה רגילה.

**מיומנויות נלוות:** AVG.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | הזמנה | `amount`, `order_date` |
| פלט | כלל התקופה | `avg_order_amount` |

```sql
SELECT AVG(amount) AS avg_order_amount
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01';
```

**דגשים:** כל הזמנה בעלת משקל שווה; לא ממוצע ללקוח.

### שאלה 4 — מספר קונים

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

### שאלה 5 — פעילות לקוחות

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

### שאלה 6 — הכנסות חודשיות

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

### שאלה 7 — פרופיל רכישות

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

### שאלה 8 — כמות יחידות לפי מוצר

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

### שאלה 9 — התפלגות סכומי הזמנות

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

### שאלה 10 — תרומת הזמנות גדולות

**דפוס מרכזי:** אגרגציה מותנית.

**מיומנויות נלוות:** SUM, IF, COALESCE.

**שלבי פתרון ומבנה הטבלאות**

| שלב | מה מייצגת שורה | עמודות עיקריות |
|---|---|---|
| מקור | הזמנה | `amount` |
| פלט | כלל התקופה | `revenue`, `large_revenue` |

```sql
SELECT COALESCE(SUM(amount), 0) AS revenue,
  COALESCE(SUM(IF(amount >= 1000, amount, 0)), 0) AS large_revenue
FROM `interview_shop_clean.orders`
WHERE order_date >= DATE '2025-01-01' AND order_date < DATE '2026-01-01';
```

**דגשים:** סכום ההזמנות שעומדות בתנאי, לא ספירתן.

### שאלה 11 — שווי לפי מדרגת הזמנה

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

**דגשים:** אפס במקום NULL היה מכניס הזמנות לא רלוונטיות למכנה. אם אין ערך מתאים, AVG מחזירה NULL.

### שאלה 12 — שיעור הזמנות גדולות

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

### שאלה 13 — מדרגות הזמנה חודשיות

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

### שאלה 14 — תוצאות ניסיונות תשלום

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

### שאלה 15 — הזמנות לפי ערוץ גיוס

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

### שאלה 16 — יחידות לפי קטגוריה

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

### שאלה 17 — הוצאה שנתית ממוצעת לקונה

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

### שאלה 18 — קונים חוזרים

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

### שאלה 19 — התפלגות תדירות רכישה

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

### שאלה 20 — פילוח קונים לפי הוצאה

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

### שאלה 21 — הזמנות מול הממוצע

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

### שאלה 22 — הוצאה ממוצעת לקונה לפי ערוץ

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

### שאלה 23 — מדרגות הוצאה לפי ערוץ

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

### שאלה 24 — קונים מעל ממוצע הערוץ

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

### שאלה 25 — היקף רכישות יקרות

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

### שאלה 26 — מספר קונים בעלי הוצאה גבוהה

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

### שאלה 27 — הכנסה לפי ערוץ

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

### שאלה 28 — מספר לקוחות ממוצע בחודש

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

### שאלה 29 — רשימת קונים חוזרים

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

**דגשים:** סינון קבוצות אינו לבדו אגרגציה שנייה; בניגוד לשאלה 18, אין ספירה של הקבוצות.

### שאלה 30 — המרות לפי ערוץ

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

### שאלה 31 — הזמנות מרובות יחידות והכנסותיהן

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

### שאלה 32 — השוואת שווי בין שנים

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

### שאלה 33 — היקף פעילות תשלומים חודשי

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

### שאלה 34 — תדירות ביקורים של לקוחות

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

### שאלה 35 — לקוחות ללא רכישה מול לקוחות קונים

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

**דגשים:** אפשר גם DISTINCT של קונים או EXISTS. זו שאלת קיום בשילוב אגרגציה, לא בהכרח אגרגציה על אגרגציה. שומרים לקוחות ללא הזמנות.

### שאלה 36 — קונים פעילים ובעלי הוצאה גבוהה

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
