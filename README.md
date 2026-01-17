# 🛒 Zepto E-commerce SQL – Portfolio Project

This repository contains my **Zepto E-commerce SQL portfolio project**, where I analyzed a real-world e-commerce inventory dataset scraped from **Zepto**, one of India’s fastest-growing quick-commerce platforms. The project focuses on applying **SQL for data exploration, cleaning, and business-driven analysis**, closely mirroring how data analysts work in retail and e-commerce environments.

This README outlines **what I worked on, how I approached the analysis, and the type of insights derived**, rather than serving as a tutorial.

---

## Project Purpose

The purpose of this project is to:

- Practice hands-on SQL using a realistic e-commerce inventory dataset
- Simulate real analyst workflows in retail and product analytics
- Explore product pricing, availability, and inventory patterns
- Build a strong SQL-focused portfolio project for GitHub, LinkedIn, and interviews

---

## Dataset Overview

- Source: Kaggle (Zepto inventory dataset scraped from Zepto’s product listings)
- Each row represents a unique **SKU (Stock Keeping Unit)**
- Duplicate product names exist due to variations in package size, weight, discounts, and categories — similar to real catalog data

**Key Columns:**
- sku_id – Unique identifier for each product entry
- name – Product name
- category – Product category
- mrp – Maximum Retail Price (converted from paise to ₹)
- discountPercent – Discount applied on MRP
- discountedSellingPrice – Final selling price (₹)
- availableQuantity – Units available in inventory
- weightInGms – Product weight in grams
- outOfStock – Stock availability flag
- quantity – Units per package

---

## What I Did in This Project

### Database & Table Setup

- Designed a SQL table with appropriate data types
- Created a structured inventory table to simulate an e-commerce backend database
- Imported raw CSV data into PostgreSQL
- Resolved encoding issues during data import

**Tools:** PostgreSQL

---

### Data Exploration (EDA using SQL)

- Analyzed the overall size and structure of the dataset
- Checked for missing and inconsistent values
- Identified distinct product categories
- Compared in-stock vs out-of-stock products
- Detected duplicate product names representing multiple SKUs

---

### Data Cleaning

- Removed invalid records where pricing values were zero
- Standardized pricing by converting values from paise to rupees
- Ensured data consistency for business analysis

---

### Business Analysis & Insights (SQL)

Using SQL queries, I analyzed:

- Best-value products based on discount percentage
- High-MRP products that are currently out of stock
- Estimated potential revenue by product category
- Premium-priced products with minimal discounts
- Categories offering the highest average discounts
- Price-per-gram to identify value-for-money products
- Product grouping based on weight (Low, Medium, Bulk)
- Total inventory weight by category

---

## Key Areas of Analysis

- Product pricing and discount strategies
- Inventory availability and stock gaps
- Revenue potential by category
- Value-for-money product identification
- Weight-based product segmentation

---


## Notes

- This project is created for **learning and portfolio purposes**
- The dataset simulates real-world e-commerce inventory data
- Insights are derived based on the available dataset and scope

---

## Summary

This project demonstrates my ability to use SQL to explore, clean, and analyze real-world e-commerce data, with a strong focus on business-relevant insights related to pricing, inventory, and product strategy.

