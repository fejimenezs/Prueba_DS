# 🧾 Análisis de Ventas - Prueba de Desempeño DS

## 📘 Introducción

Este proyecto tiene como objetivo analizar una base de datos de ventas proveniente de PostgreSQL, explorando patrones de comportamiento de clientes, desempeño de productos y categorías, y generando métricas clave de negocio (**KPIs**) mediante Python, Pandas, NumPy y SQLAlchemy.

El análisis se realizó en un entorno controlado con **Visual Studio Code** y **Jupyter Notebook**, conectado a una base de datos PostgreSQL local a través de DBeaver.

---

## 🎯 Objetivo del análisis

1. Explorar las tablas principales del sistema de ventas:  
   `customer`, `order`, `order_item`, `product` y `category`.
2. Construir una tabla consolidada a nivel de **ítem y pedido**, integrando producto y categoría.
3. Calcular métricas de tendencia central, dispersión y rendimiento comercial.
4. Visualizar los resultados de manera clara y comprensible.
5. Extraer **insights accionables** y generar **recomendaciones estratégicas** basadas en la evidencia.

---

## ⚙️ Configuración técnica

- **Lenguaje:** Python 3.12  
- **Librerías principales:**  
  `pandas`, `numpy`, `sqlalchemy`, `matplotlib`, `seaborn`, `scipy`  
- **Base de datos:** PostgreSQL  
- **Conexión:** `postgresql+psycopg2://postgres:Qwe.123*@localhost:5432/postgres`

**Estructura de tablas analizadas:**
- `customer`: Información de clientes.
- `order`: Pedidos realizados.
- `order_item`: Ítems vendidos en cada pedido.
- `product`: Detalles de cada producto.
- `category`: Clasificación de productos.

---

## 📊 Construcción de la tabla de ventas

Se creó una tabla consolidada (`df_items`) a nivel de **ítem**, integrando información de pedidos, productos, categorías y clientes.

**Consulta SQL base:**

```sql
SELECT
    o.id_order,
    COALESCE(o.payment_date, o.created_at) AS order_date,
    cu.id_customer,
    cu.full_name AS customer_name,
    p.id_product,
    p.name AS product_name,
    c.id_category,
    c.name AS category_name,
    oi.amount AS quantity,
    oi.price AS unit_price,
    oi.subtotal AS line_total
FROM order_item oi
JOIN "order" o ON o.id_order = oi.order_id
JOIN product p ON p.id_product = oi.product_id
JOIN category c ON c.id_category = p.category_id
JOIN customer cu ON cu.id_customer = o.customer_id
ORDER BY order_date DESC, o.id_order, p.name;



ingles:


# 🧾 Sales Analysis - Performance Test DS

## 📘 Introduction

This project aims to analyze a PostgreSQL sales database, exploring customer behavior patterns, product and category performance, and generating key business metrics (**KPIs**) using Python, Pandas, NumPy, and SQLAlchemy.

The analysis was conducted in a controlled environment using **Visual Studio Code** and **Jupyter Notebook**, connected to a local PostgreSQL database through DBeaver.

---

## 🎯 Analysis Objective

1. Explore the main sales tables:  
   `customer`, `order`, `order_item`, `product`, and `category`.  
2. Build a consolidated table at the **item and order level**, integrating product and category information.  
3. Compute metrics for central tendency, dispersion, and commercial performance.  
4. Visualize the results clearly and effectively.  
5. Extract **data-driven insights** and provide **strategic recommendations**.

---

## ⚙️ Technical Setup

- **Language:** Python 3.12  
- **Main Libraries:**  
  `pandas`, `numpy`, `sqlalchemy`, `matplotlib`, `seaborn`, `scipy`  
- **Database:** PostgreSQL  
- **Connection string:**  
  `postgresql+psycopg2://postgres:Qwe.123*@localhost:5432/postgres`

**Tables analyzed:**
- `customer`: Customer information  
- `order`: Orders placed  
- `order_item`: Items sold per order  
- `product`: Product details  
- `category`: Product classifications  

---

## 📊 Building the Sales Table

A consolidated table (`df_items`) was created at the **item level**, integrating data from orders, products, categories, and customers.

**Base SQL query:**

```sql
SELECT
    o.id_order,
    COALESCE(o.payment_date, o.created_at) AS order_date,
    cu.id_customer,
    cu.full_name AS customer_name,
    p.id_product,
    p.name AS product_name,
    c.id_category,
    c.name AS category_name,
    oi.amount AS quantity,
    oi.price AS unit_price,
    oi.subtotal AS line_total
FROM order_item oi
JOIN "order" o ON o.id_order = oi.order_id
JOIN product p ON p.id_product = oi.product_id
JOIN category c ON c.id_category = p.category_id
JOIN customer cu ON cu.id_customer = o.customer_id
ORDER BY order_date DESC, o.id_order, p.name;
