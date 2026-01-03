/* ===============================
   1. TOTAL REVENUE
================================ */
SELECT 
    SUM(total_sales) AS total_revenue
FROM sales_gold;


/* ===============================
   2. REVENUE PER BULAN
================================ */
SELECT 
    DATE_FORMAT(date, '%Y-%m') AS month,
    SUM(total_sales) AS revenue
FROM sales_gold
GROUP BY month
ORDER BY month;


/* ===============================
   3. GROWTH MoM
================================ */
WITH monthly_sales AS (
    SELECT 
        DATE_FORMAT(date, '%Y-%m') AS month,
        SUM(total_sales) AS revenue
    FROM sales_gold
    GROUP BY month
)
SELECT 
    month,
    revenue,
    revenue - LAG(revenue) OVER (ORDER BY month) AS growth_value,
    ROUND(
        (revenue - LAG(revenue) OVER (ORDER BY month)) 
        / LAG(revenue) OVER (ORDER BY month) * 100, 2
    ) AS growth_percent
FROM monthly_sales;


/* ===============================
   4. AVERAGE TRANSACTION VALUE
================================ */
SELECT 
    AVG(total_sales) AS avg_transaction_value
FROM sales_gold;


/* ===============================
   5. TOP 5 TRANSAKSI TERBESAR
================================ */
SELECT 
    transaction_id,
    customer_name,
    total_sales
FROM sales_gold
ORDER BY total_sales DESC
LIMIT 5;


/* ===============================
   6. REVENUE PER PRODUCT TYPE
================================ */
SELECT 
    product_type,
    SUM(total_sales) AS revenue
FROM sales_gold
GROUP BY product_type
ORDER BY revenue DESC;


/* ===============================
   7. REVENUE PER ITEM NAME
================================ */
SELECT 
    item_name,
    SUM(total_sales) AS revenue
FROM sales_gold
GROUP BY item_name
ORDER BY revenue DESC;


/* ===============================
   8. TOTAL WEIGHT PER PRODUK
================================ */
SELECT 
    item_name,
    SUM(weight_oz) AS total_weight_oz
FROM sales_gold
GROUP BY item_name
ORDER BY total_weight_oz DESC;


/* ===============================
   9. AVG PRICE PER OZ PER PRODUCT
================================ */
SELECT 
    product_type,
    ROUND(AVG(price_per_oz),2) AS avg_price_per_oz
FROM sales_gold
GROUP BY product_type;


/* ===============================
   10. DISTRIBUSI PAYMENT METHOD
================================ */
SELECT 
    payment_method,
    COUNT(*) AS total_transaction,
    SUM(total_sales) AS total_revenue
FROM sales_gold
GROUP BY payment_method
ORDER BY total_revenue DESC;


/* ===============================
   11. TRANSAKSI PER KOTA
================================ */
SELECT 
    city,
    COUNT(*) AS total_transaction
FROM sales_gold
GROUP BY city
ORDER BY total_transaction DESC;


/* ===============================
   12. REVENUE PER STATE
================================ */
SELECT 
    state,
    SUM(total_sales) AS revenue
FROM sales_gold
GROUP BY state
ORDER BY revenue DESC;


/* ===============================
   13. TOP 5 STATE BY REVENUE
================================ */
SELECT 
    state,
    SUM(total_sales) AS revenue
FROM sales_gold
GROUP BY state
ORDER BY revenue DESC
LIMIT 5;


/* ===============================
   14. TOP CUSTOMER BY TOTAL SPENDING
================================ */
SELECT 
    customer_name,
    SUM(total_sales) AS total_spending
FROM sales_gold
GROUP BY customer_name
ORDER BY total_spending DESC;


/* ===============================
   15. CUSTOMER DENGAN FREKUENSI TERBANYAK
================================ */
SELECT 
    customer_name,
    COUNT(*) AS total_transaction
FROM sales_gold
GROUP BY customer_name
ORDER BY total_transaction DESC;


/* ===============================
   16. GOLD BAR vs GOLD COIN vs JEWELRY
================================ */
SELECT 
    product_type,
    COUNT(*) AS total_transaction,
    SUM(total_sales) AS revenue
FROM sales_gold
GROUP BY product_type;


/* ===============================
   17. TRANSAKSI DI ATAS RATA-RATA
================================ */
SELECT *
FROM sales_gold
WHERE total_sales > (
    SELECT AVG(total_sales) FROM sales_gold
);


/* ===============================
   18. OUTLIER TRANSAKSI (TOP 10%)
================================ */
SELECT *
FROM sales_gold
ORDER BY total_sales DESC
LIMIT CEIL((SELECT COUNT(*) * 0.1 FROM sales_gold));


/* ===============================
   19. PRICE PER OZ TERMAHAL & TERMURAH
================================ */
SELECT 
    MAX(price_per_oz) AS max_price_per_oz,
    MIN(price_per_oz) AS min_price_per_oz
FROM sales_gold;


/* ===============================
   20. PARETO 80/20 TRANSACTION
================================ */
WITH ranked_sales AS (
    SELECT 
        transaction_id,
        total_sales,
        SUM(total_sales) OVER () AS total_revenue,
        SUM(total_sales) OVER (ORDER BY total_sales DESC) AS cumulative_sales
    FROM sales_gold
)
SELECT *
FROM ranked_sales
WHERE cumulative_sales <= total_revenue * 0.8;


/* ===============================
   21. SALES BUCKET DISTRIBUTION
================================ */
SELECT 
    CASE 
        WHEN total_sales < 1000 THEN '< 1K'
        WHEN total_sales BETWEEN 1000 AND 2000 THEN '1K - 2K'
        WHEN total_sales BETWEEN 2001 AND 3000 THEN '2K - 3K'
        ELSE '> 3K'
    END AS sales_bucket,
    COUNT(*) AS total_transaction
FROM sales_gold
GROUP BY sales_bucket;


/* ===============================
   22. RANKING PRODUK BY REVENUE
================================ */
SELECT 
    item_name,
    SUM(total_sales) AS revenue,
    RANK() OVER (ORDER BY SUM(total_sales) DESC) AS ranking
FROM sales_gold
GROUP BY item_name;
