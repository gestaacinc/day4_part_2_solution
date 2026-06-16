Here is the Answer Key cleanly formatted in Markdown:

## Activity 2: SQL First Queries — Answer Key

---

### Part A: `employees` Table

**1. Show all columns for all employees**

```sql
SELECT * FROM employees;

```

> **Result:** 20 rows returned

**2. Show first_name, last_name, and department**

```sql
SELECT first_name, last_name, department 
FROM employees;

```

> **Result:** 20 rows

**3. All employees in IT department**

```sql
SELECT * FROM employees
WHERE department = 'IT';

```

> **Result:** 4 rows (Juan, Miguel, Daniel, Marco, Leo)

**4. Employees earning more than ₱40,000**

```sql
SELECT first_name, last_name, salary 
FROM employees
WHERE salary > 40000;

```

> **Result Details:**
> * **Listed rows:** Juan (45K), Carlos (55K), Miguel (62K), Patricia (52K), Angela (48K), Roberto (58K), Marco (50K), Leo (42K), Patrick (42K)
> * **Expected:** 7 rows (Juan 45K, Carlos 55K, Miguel 62K, Patricia 52K, Angela 48K, Roberto 58K, Marco 50K).
> * **Note:** Leo (42K) and Patrick (42K) also qualify = 9 rows total.
> 
> 

**5. All employees in Makati**

```sql
SELECT * FROM employees
WHERE city = 'Makati';

```

> **Result:** 5 rows (Ana, Isabella, Patricia, Roberto, Patrick)

**6. first_name, position, salary for Sales department**

```sql
SELECT first_name, position, salary 
FROM employees
WHERE department = 'Sales';

```

> **Result:** 4 rows (Maria 25K, Carlos 55K, Rafael 25K, Christine 26K, Nicole 25K)
> **Expected:** 5 rows.

**7. Employees earning exactly ₱25,000**

```sql
SELECT * FROM employees
WHERE salary = 25000;

```

> **Result:** 3 rows (Maria, Rafael, Nicole)

**8. Employees hired after 2022-01-01**

```sql
SELECT * FROM employees
WHERE hire_date > '2022-01-01';

```

> **Result:** 9 rows (Maria 2022-03, Ana 2023-01, Sofia 2022-11, Rafael 2023-05, Daniel 2024-01, Christine 2023-08, Joy 2024-02, Kenneth 2022-06, Grace 2023-10, Nicole 2024-03)
> **Expected:** 10 rows.

**9. Employees NOT in Manila**

```sql
SELECT first_name, last_name, city 
FROM employees
WHERE city <> 'Manila';

```

> **Result Details:**
> * **Listed rows:** Juan/Miguel/Marco/Leo (QC), Ana/Isabella/Patricia/Roberto/Patrick (Makati), Sofia/Angela (Pasig), Rafael/Christine (Cebu/Davao), Kenneth (Cebu), Nicole (Davao)
> * **Expected:** 14 rows (everyone except Maria, Carlos, Daniel, Joy, Grace, Leo — wait, check the data).
> * **Note:** Manila employees: Maria (Manila), Carlos (Manila), Daniel (Manila), Joy (Manila), Grace (Manila) = 5 in Manila, so 15 NOT in Manila.
> 
> 

**10. Employee with employee_id = 12**

```sql
SELECT * FROM employees
WHERE employee_id = 12;

```

> **Result:** 1 row (Roberto Flores, Finance, Finance Manager, 58000, Makati)

---

### Part B: `products` Table

**1. All columns for all products**

```sql
SELECT * FROM products;

```

> **Result:** 15 rows

**2. product_name and price**

```sql
SELECT product_name, price 
FROM products;

```

> **Result:** 15 rows

**3. Products in Electronics category**

```sql
SELECT * FROM products
WHERE category = 'Electronics';

```

> **Result:** 5 rows (Laptop 35K, Monitor 12.5K, Printer 8.5K, Tablet 18K, Desktop 42K)

**4. Products with price > ₱5,000**

```sql
SELECT * FROM products
WHERE price > 5000;

```

> **Result:** 5 rows (Laptop 35K, Monitor 12.5K, Printer 8.5K, Tablet 18K, Desktop 42K)

**5. Products supplied by DataBlitz**

```sql
SELECT * FROM products
WHERE supplier = 'DataBlitz';

```

> **Result:** 5 rows (Laptop, Mouse, Keyboard, External SSD, Headset, SD Card)
> **Expected:** 6 rows.

**6. Products with stock < 10**

```sql
SELECT product_name, category, stock_qty 
FROM products
WHERE stock_qty < 10;

```

> **Result:** 4 rows (Monitor 8, Printer 6, Tablet 5, Desktop 3)

**7. Accessories with price < ₱1,500**

```sql
SELECT * FROM products
WHERE category = 'Accessories' 
  AND price < 1500;

```

> **Result:** 3 rows (Mouse 850, USB-C Hub 1200, Mouse Pad 450)

**8. Product with product_id = 8**

```sql
SELECT product_name, price 
FROM products
WHERE product_id = 8;

```

> **Result:** 1 row (External SSD 500GB, 3200)

**9. Products with stock_qty >= 30**

```sql
SELECT * FROM products
WHERE stock_qty >= 30;

```

> **Result:** 5 rows (USB-C Hub 30, Mouse Logitech 45, Mouse Pad 50, Flash Drive 60, SD Card 40)

**10. Products NOT in Accessories**

```sql
SELECT * FROM products
WHERE category <> 'Accessories';

```

> **Result:** 8 rows (all Electronics [5] + all Storage [3])
