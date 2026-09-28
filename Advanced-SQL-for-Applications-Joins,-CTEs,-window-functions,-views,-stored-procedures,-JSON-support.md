# Advanced SQL for Applications

Materi ini membahas join, CTE, window function, view, stored procedure, dan JSON. Contoh memakai PostgreSQL.

## Daftar Isi

1. [Data Contoh](#1-data-contoh)
2. [Joins](#2-joins)
3. [CTE](#3-cte)
4. [Window Functions](#4-window-functions)
5. [Views](#5-views)
6. [Stored Procedures](#6-stored-procedures)
7. [JSON](#7-json)

---

## 1. Data Contoh

```sql
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    name        VARCHAR(100) NOT NULL,
    city        VARCHAR(50)
);

CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    name       VARCHAR(100) NOT NULL,
    category   VARCHAR(50),
    price      NUMERIC(12,2) NOT NULL
);

CREATE TABLE orders (
    order_id     SERIAL PRIMARY KEY,
    customer_id  INT REFERENCES customers(customer_id),
    order_date   DATE,
    status       VARCHAR(20),
    total_amount NUMERIC(14,2) DEFAULT 0
);

CREATE TABLE order_items (
    order_item_id SERIAL PRIMARY KEY,
    order_id      INT REFERENCES orders(order_id),
    product_id    INT REFERENCES products(product_id),
    quantity      INT NOT NULL,
    unit_price    NUMERIC(12,2) NOT NULL
);

CREATE TABLE employees (
    employee_id SERIAL PRIMARY KEY,
    name        VARCHAR(100) NOT NULL,
    manager_id  INT REFERENCES employees(employee_id)
);

INSERT INTO customers (name, city) VALUES
('Andi', 'Surabaya'), ('Budi', 'Jakarta'),
('Citra', 'Surabaya'), ('Dewi', 'Bandung');

INSERT INTO products (name, category, price) VALUES
('Laptop', 'Elektronik', 12000000), ('Mouse', 'Elektronik', 150000),
('Buku SQL', 'Buku', 120000), ('Kursi', 'Furnitur', 850000);

INSERT INTO orders (customer_id, order_date, status, total_amount) VALUES
(1, '2026-01-10', 'paid', 12150000), (1, '2026-02-15', 'paid', 120000),
(2, '2026-02-20', 'pending', 850000), (3, '2026-03-05', 'paid', 270000);

INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
(1, 1, 1, 12000000), (1, 2, 1, 150000), (2, 3, 1, 120000),
(3, 4, 1, 850000), (4, 2, 1, 150000), (4, 3, 1, 120000);

INSERT INTO employees (name, manager_id) VALUES
('Direktur', NULL), ('Manajer A', 1), ('Manajer B', 1),
('Staf A1', 2), ('Staf A2', 2), ('Staf B1', 3);
```

Dewi sengaja belum punya order, untuk contoh `LEFT JOIN`.

---

## 2. Joins

Join menggabungkan data dari beberapa tabel berdasarkan kolom yang saling berhubungan.

| Jenis | Hasil |
|---|---|
| `INNER JOIN` | Hanya baris yang cocok di kedua tabel |
| `LEFT JOIN` | Semua baris tabel kiri, yang tidak cocok diisi `NULL` |
| `RIGHT JOIN` | Kebalikan `LEFT JOIN` |
| `FULL JOIN` | Semua baris dari kedua tabel |
| `CROSS JOIN` | Semua kombinasi baris |

### INNER JOIN

```sql
SELECT c.name, o.order_id, o.total_amount
FROM customers c
INNER JOIN orders o ON o.customer_id = c.customer_id;
```

Dewi tidak muncul karena tidak punya order.

### LEFT JOIN

```sql
SELECT c.name, COUNT(o.order_id) AS jumlah_order
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.name;
```

Dewi muncul dengan jumlah order 0. Gunakan `COUNT(o.order_id)`, bukan `COUNT(*)`, supaya baris tanpa order tidak ikut terhitung.

### Mencari Data yang Tidak Punya Pasangan

Contoh: pelanggan yang belum pernah order.

```sql
SELECT c.*
FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);
```

Hindari `NOT IN` untuk kasus ini, karena hasilnya bisa kosong jika subquery mengandung `NULL`.

### Join Banyak Tabel

```sql
SELECT c.name AS pelanggan, p.name AS produk, oi.quantity
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id   = o.order_id
JOIN products p     ON p.product_id  = oi.product_id;
```

### SELF JOIN

Dipakai saat tabel berelasi dengan dirinya sendiri, misalnya karyawan dan atasannya.

```sql
SELECT e.name AS karyawan, m.name AS atasan
FROM employees e
LEFT JOIN employees m ON m.employee_id = e.manager_id;
```

### LATERAL JOIN

`LATERAL` membuat subquery bisa memakai kolom dari tabel di sebelah kirinya. Contoh: 2 order terbaru tiap pelanggan.

```sql
SELECT c.name, lo.order_id, lo.order_date
FROM customers c
LEFT JOIN LATERAL (
    SELECT order_id, order_date
    FROM orders o
    WHERE o.customer_id = c.customer_id
    ORDER BY order_date DESC
    LIMIT 2
) lo ON true;
```

### Tips Performa

Beri index pada kolom yang dipakai di `ON`, terutama foreign key. Gunakan `EXPLAIN ANALYZE` untuk melihat cara query dijalankan.

```sql
CREATE INDEX idx_orders_customer ON orders(customer_id);
CREATE INDEX idx_items_order     ON order_items(order_id);
```

---

## 3. CTE

CTE (Common Table Expression) adalah query sementara yang diberi nama dengan `WITH`. Gunanya memecah query panjang menjadi langkah-langkah yang lebih mudah dibaca.

### CTE Dasar

Pelanggan dengan total belanja di atas rata-rata:

```sql
WITH total_per_customer AS (
    SELECT customer_id, SUM(total_amount) AS total_belanja
    FROM orders
    WHERE status = 'paid'
    GROUP BY customer_id
)
SELECT c.name, t.total_belanja
FROM total_per_customer t
JOIN customers c ON c.customer_id = t.customer_id
WHERE t.total_belanja > (SELECT AVG(total_belanja) FROM total_per_customer);
```

CTE bisa ditulis lebih dari satu, dipisahkan koma, dan CTE di bawah boleh memakai CTE di atasnya.

### Recursive CTE

Dipakai untuk data berjenjang seperti struktur organisasi. Terdiri dari dua bagian yang digabung dengan `UNION ALL`: bagian awal (anchor) dan bagian rekursif yang memanggil CTE itu sendiri.

```sql
WITH RECURSIVE org AS (
    SELECT employee_id, name, 0 AS level, name::text AS path
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT e.employee_id, e.name, o.level + 1, o.path || ' > ' || e.name
    FROM employees e
    JOIN org o ON e.manager_id = o.employee_id
)
SELECT level, path FROM org ORDER BY path;
```

Hasil:

```
0 | Direktur
1 | Direktur > Manajer A
2 | Direktur > Manajer A > Staf A1
2 | Direktur > Manajer A > Staf A2
1 | Direktur > Manajer B
2 | Direktur > Manajer B > Staf B1
```

Pastikan ada kondisi yang menghentikan rekursi. Jika datanya bisa membentuk siklus, query bisa berjalan tanpa henti.

---

## 4. Window Functions

Window function menghitung nilai berdasarkan sekelompok baris tanpa menggabungkannya. Berbeda dengan `GROUP BY`, semua baris tetap tampil.

```sql
fungsi() OVER (
    PARTITION BY kolom_grup
    ORDER BY kolom_urut
)
```

`PARTITION BY` membagi baris ke dalam grup, dan `ORDER BY` mengatur urutan di dalam grup. Keduanya opsional.

```sql
SELECT order_id, customer_id, total_amount,
       SUM(total_amount) OVER (PARTITION BY customer_id) AS total_pelanggan
FROM orders;
```

### Ranking

```sql
SELECT name, category, price,
       ROW_NUMBER() OVER (PARTITION BY category ORDER BY price DESC) AS row_num,
       RANK()       OVER (PARTITION BY category ORDER BY price DESC) AS rnk,
       DENSE_RANK() OVER (PARTITION BY category ORDER BY price DESC) AS dense_rnk
FROM products;
```

Perbedaannya terlihat pada nilai kembar. Untuk harga 100, 100, 80:

| Harga | `ROW_NUMBER` | `RANK` | `DENSE_RANK` |
|---|---|---|---|
| 100 | 1 | 1 | 1 |
| 100 | 2 | 1 | 1 |
| 80  | 3 | 3 | 2 |

### Top-N per Grup

Window function tidak bisa dipakai langsung di `WHERE`, jadi bungkus dulu dengan CTE.

```sql
WITH ranked AS (
    SELECT p.category, p.name, SUM(oi.quantity) AS qty,
           ROW_NUMBER() OVER (
               PARTITION BY p.category ORDER BY SUM(oi.quantity) DESC
           ) AS rn
    FROM order_items oi
    JOIN products p ON p.product_id = oi.product_id
    GROUP BY p.category, p.name
)
SELECT category, name, qty FROM ranked WHERE rn = 1;
```

### LAG dan LEAD

`LAG` mengambil nilai dari baris sebelumnya, `LEAD` dari baris sesudahnya.

```sql
SELECT order_id, customer_id, order_date, total_amount,
       LAG(total_amount) OVER (PARTITION BY customer_id ORDER BY order_date) AS order_sebelumnya
FROM orders;
```

### Running Total dan Moving Average

```sql
SELECT order_date, total_amount,
       SUM(total_amount) OVER (ORDER BY order_date, order_id) AS running_total,
       AVG(total_amount) OVER (
           ORDER BY order_date, order_id
           ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
       ) AS rata_rata_3_terakhir
FROM orders;
```

Bagian `ROWS BETWEEN ...` disebut frame, yaitu rentang baris yang ikut dihitung.

---

## 5. Views

View adalah query yang disimpan dengan nama tertentu dan bisa dipakai seperti tabel. View tidak menyimpan data, query di dalamnya dijalankan setiap kali view dipanggil.

```sql
CREATE VIEW v_order_detail AS
SELECT o.order_id, o.order_date, o.status,
       c.name AS pelanggan,
       p.name AS produk,
       oi.quantity * oi.unit_price AS subtotal
FROM orders o
JOIN customers c    ON c.customer_id = o.customer_id
JOIN order_items oi ON oi.order_id   = o.order_id
JOIN products p     ON p.product_id  = oi.product_id;

SELECT pelanggan, SUM(subtotal) AS total
FROM v_order_detail
WHERE status = 'paid'
GROUP BY pelanggan;
```

Manfaat view: menyederhanakan query yang berulang, dan membatasi kolom yang boleh diakses user tertentu.

```sql
CREATE VIEW v_customer_public AS
SELECT customer_id, name, city FROM customers;

GRANT SELECT ON v_customer_public TO app_readonly;
```

### Materialized View

Menyimpan hasil query secara fisik, sehingga pembacaan cepat. Datanya baru diperbarui saat di-`REFRESH`. Cocok untuk laporan yang berat.

```sql
CREATE MATERIALIZED VIEW mv_monthly_revenue AS
SELECT date_trunc('month', order_date) AS bulan,
       SUM(total_amount) AS revenue
FROM orders
WHERE status = 'paid'
GROUP BY 1;

CREATE UNIQUE INDEX idx_mv_monthly ON mv_monthly_revenue(bulan);

REFRESH MATERIALIZED VIEW mv_monthly_revenue;

-- tanpa mengunci pembacaan (butuh unique index)
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_monthly_revenue;
```

| | View | Materialized View |
|---|---|---|
| Menyimpan data | Tidak | Ya |
| Data selalu terbaru | Ya | Tidak, perlu refresh |
| Bisa diberi index | Tidak | Ya |

MySQL tidak punya materialized view. Alternatifnya berupa tabel ringkasan yang diperbarui secara terjadwal.

---

## 6. Stored Procedures

Function dan procedure adalah kode yang disimpan di database dan dijalankan di sana. Di PostgreSQL biasanya ditulis dengan PL/pgSQL.

| | Function | Procedure |
|---|---|---|
| Dipanggil dengan | `SELECT fungsi(...)` | `CALL prosedur(...)` |
| Mengembalikan nilai | Ya | Tidak wajib |
| Bisa `COMMIT`/`ROLLBACK` | Tidak | Ya |

### Function

```sql
CREATE FUNCTION hitung_diskon(p_total NUMERIC)
RETURNS NUMERIC
LANGUAGE sql
IMMUTABLE
AS $$
    SELECT CASE
        WHEN p_total >= 10000000 THEN p_total * 0.10
        WHEN p_total >=  1000000 THEN p_total * 0.05
        ELSE 0
    END;
$$;

SELECT order_id, total_amount, hitung_diskon(total_amount) AS diskon
FROM orders;
```

### Procedure

Procedure berikut membuat order beserta item-itemnya. Item dikirim dalam format JSON.

```sql
CREATE PROCEDURE create_order(
    IN    p_customer_id INT,
    IN    p_items       JSONB,
    INOUT p_order_id    INT DEFAULT NULL
)
LANGUAGE plpgsql
AS $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM customers WHERE customer_id = p_customer_id) THEN
        RAISE EXCEPTION 'Pelanggan % tidak ditemukan', p_customer_id;
    END IF;

    INSERT INTO orders (customer_id, order_date, status)
    VALUES (p_customer_id, CURRENT_DATE, 'pending')
    RETURNING order_id INTO p_order_id;

    INSERT INTO order_items (order_id, product_id, quantity, unit_price)
    SELECT p_order_id, x.product_id, x.quantity, p.price
    FROM jsonb_to_recordset(p_items) AS x(product_id INT, quantity INT)
    JOIN products p ON p.product_id = x.product_id;

    UPDATE orders
    SET total_amount = (
        SELECT COALESCE(SUM(quantity * unit_price), 0)
        FROM order_items WHERE order_id = p_order_id
    )
    WHERE order_id = p_order_id;
END;
$$;

CALL create_order(
    1,
    '[{"product_id": 1, "quantity": 1}, {"product_id": 3, "quantity": 2}]',
    NULL
);
```

Semua langkah berjalan dalam satu transaksi. Jika ada yang gagal, semuanya dibatalkan.

### Penanganan Error

Gunakan `RAISE EXCEPTION` untuk melempar error, dan blok `EXCEPTION` untuk menangkapnya.

```sql
CREATE PROCEDURE cancel_order(p_order_id INT)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE orders SET status = 'cancelled' WHERE order_id = p_order_id;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Order % tidak ditemukan', p_order_id;
    END IF;
END;
$$;
```

Saat dipanggil dari aplikasi, kirim nilai sebagai parameter (`$1`, `$2`), jangan disambung ke string SQL, supaya aman dari SQL injection.

---

## 7. JSON

Database modern bisa menyimpan dan meng-query JSON. Cocok untuk data yang strukturnya berbeda-beda antar baris, seperti spesifikasi produk. Data inti yang sering di-join atau difilter tetap lebih baik di kolom biasa.

PostgreSQL punya tipe `json` dan `jsonb`. Gunakan `jsonb`, karena lebih cepat di-query dan bisa diberi index.

```sql
ALTER TABLE products ADD COLUMN attributes JSONB DEFAULT '{}';

UPDATE products
SET attributes = '{"brand": "Lenovo", "ram_gb": 16, "tags": ["kantor", "gaming"]}'
WHERE name = 'Laptop';

UPDATE products
SET attributes = '{"brand": "Logitech", "wireless": true, "tags": ["aksesoris"]}'
WHERE name = 'Mouse';
```

### Operator Utama

| Operator | Fungsi | Contoh |
|---|---|---|
| `->` | Ambil field sebagai JSON | `attributes -> 'brand'` |
| `->>` | Ambil field sebagai teks | `attributes ->> 'brand'` |
| `@>` | Mengandung JSON tertentu | `attributes @> '{"brand":"Lenovo"}'` |
| `?` | Key ada | `attributes ? 'wireless'` |
| `\|\|` | Menggabungkan JSONB | `attributes \|\| '{"warna":"hitam"}'` |
| `-` | Menghapus key | `attributes - 'wireless'` |

```sql
SELECT name,
       attributes ->> 'brand'         AS brand,
       (attributes ->> 'ram_gb')::int AS ram
FROM products;

SELECT name FROM products WHERE attributes @> '{"brand": "Logitech"}';
SELECT name FROM products WHERE attributes -> 'tags' ? 'gaming';
```

### Mengubah JSON

```sql
-- menambah atau menimpa key
UPDATE products SET attributes = attributes || '{"warna": "hitam"}'
WHERE name = 'Mouse';

-- mengubah nilai pada path tertentu
UPDATE products SET attributes = jsonb_set(attributes, '{ram_gb}', '32')
WHERE name = 'Laptop';

-- menghapus key
UPDATE products SET attributes = attributes - 'warna'
WHERE name = 'Mouse';
```

### Membentuk JSON dari Query

Berguna untuk membuat respons API langsung dari database.

```sql
SELECT jsonb_build_object(
    'order_id',  o.order_id,
    'pelanggan', c.name,
    'items', (
        SELECT jsonb_agg(jsonb_build_object('produk', p.name, 'qty', oi.quantity))
        FROM order_items oi
        JOIN products p ON p.product_id = oi.product_id
        WHERE oi.order_id = o.order_id
    )
) AS order_json
FROM orders o
JOIN customers c ON c.customer_id = o.customer_id;
```

### Memecah JSON Menjadi Baris

```sql
-- elemen array menjadi baris
SELECT p.name, tag
FROM products p,
     jsonb_array_elements_text(p.attributes -> 'tags') AS tag;

-- array of object menjadi tabel
SELECT *
FROM jsonb_to_recordset('[{"product_id":1,"quantity":2}]')
     AS x(product_id INT, quantity INT);
```

### Index

Tanpa index, filter pada kolom JSONB memindai seluruh tabel.

```sql
CREATE INDEX idx_products_attr  ON products USING GIN (attributes);
CREATE INDEX idx_products_brand ON products ((attributes ->> 'brand'));
```

Index GIN mempercepat operator `@>` dan `?`. Index kedua khusus untuk satu field yang sering difilter.

### MySQL

MySQL punya tipe `JSON` dengan fungsi yang berbeda:

```sql
SELECT JSON_EXTRACT(attributes, '$.brand') FROM products;
UPDATE products SET attributes = JSON_SET(attributes, '$.ram_gb', 32);
```
---

## Referensi

- [PostgreSQL: Queries](https://www.postgresql.org/docs/current/queries.html)
- [PostgreSQL: Window Functions](https://www.postgresql.org/docs/current/tutorial-window.html)
- [PostgreSQL: PL/pgSQL](https://www.postgresql.org/docs/current/plpgsql.html)
- [PostgreSQL: JSON Types](https://www.postgresql.org/docs/current/datatype-json.html)
- [MySQL 8.0 Reference Manual](https://dev.mysql.com/doc/refman/8.0/en/)
