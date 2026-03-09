# MSDS 420 - Assignment 1: SQL Queries
---

## Overview

This assignment covers basic to intermediate SQL queries run against a retail business database. The database includes customers, vendors, products, invoices, and line items. The goal was to pull insights using SELECT statements, joins, subqueries, and aggregations.

---

## What the Database Covers

The schema has five core tables: customer, vendor, product, invoice, and line. Together they represent a small retail operation tracking who buys what, from which vendors, and at what price.

---

## Key Takeaways

**Inventory and Pricing**
- The most expensive product is the Hicut chain saw at $256.99, with 11 units on hand.
- Two products carry discounts greater than 5%: the Claw hammer and a Steel matting product.

**Customers**
- There are 10 customers in the system.
- 5 customers made purchases during the current invoice period.
- 5 customers did not make any purchases and may be worth a follow-up outreach.

**Vendors**
- 5 vendors are based in Tennessee.
- Vendors in Georgia offer two cloth products with discounted prices of $39.95 and $43.99.
- 16 total vendor-product pairings exist across the catalog.

**Invoices and Revenue**
- 8 invoices were recorded, all in January 2016.
- Customer 10011 had the highest spend at $444.00 for the period.
- Customer 10014 spent $422.77, making them the second highest spender.

---

##  Notes

All queries were written in PostgreSQL and run against the public schema. Joins used were primarily RIGHT JOINs to ensure all products appeared in results even if no vendor was matched. Subqueries were used in Q4 to find the max price without hardcoding a value.
