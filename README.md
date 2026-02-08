# Pharmacy Medicine Management System (Web-Based)

## Overview
This document provides a complete, end-to-end blueprint for a Pharmacy Medicine Management System with a modern, professional UI/UX. It covers product features, data model, workflows, permissions, analytics, integrations, and a Figma frame structure for fast implementation.

---

## 1. Product Scope & Core Modules

### 1.1 Medicine Management
**Purpose:** Maintain a clean, searchable, and compliant medicine catalog.

**Core Features**
- Add, edit, delete medicine records.
- Fields: Name, Brand, Category, Expiry Date, Quantity, Price, Supplier Info, Batch No, Barcode.
- Search, filter, sort, and categorize.
- Expiry & low-stock alerts.

**Key UI Components**
- Medicine list with filters, bulk actions, and export.
- Medicine form with validation and supplier lookup.
- Status badges (low stock, expired, expiring soon).

---

### 1.2 Stock & Inventory Management
**Purpose:** Track stock levels, batches, and expiry to ensure availability and compliance.

**Core Features**
- Automatic stock tracking for purchases, sales, returns.
- Batch-wise and expiry-wise stock records.
- Stock adjustment logs (reconciliation).
- Low stock notifications.

**Key UI Components**
- Inventory dashboard (current stock, expiring, low stock).
- Stock adjustment form with reason codes.
- Batch history view.

---

### 1.3 Sales & Billing (POS)
**Purpose:** Efficient point-of-sale workflow and billing accuracy.

**Core Features**
- Create invoices with itemized details (medicine, qty, price, discount, tax).
- Multi-payment support: Cash, Card, Mobile Payment.
- Returns and refunds.
- Daily/weekly/monthly sales summaries.

**Key UI Components**
- POS screen with barcode scanning.
- Cart panel with live totals.
- Payment modal with split payments.
- Invoice preview + print/download.

---

### 1.4 Reports & Analytics
**Purpose:** Operational and financial insights for decision-making.

**Core Features**
- Stock report: available, low, expired.
- Sales report with date filters.
- Profit & loss report.
- Usage trends and sales charts.
- Export to Excel and PDF.

**Key UI Components**
- Reports dashboard with filters.
- Chart widgets (line, bar, pie).
- Export button with format selection.

---

### 1.5 User & Role Management
**Purpose:** Secure access control and accountability.

**Roles**
- Admin: Full access.
- Pharmacist: Medicine, inventory, reports.
- Cashier: POS, limited inventory visibility.

**Core Features**
- Add/edit/delete users.
- Role-based access control (RBAC).
- Activity logs (audit trail).

---

### 1.6 Settings & Extra Features
**Purpose:** System configuration and operational controls.

**Core Features**
- Barcode scanning integration.
- Backup & restore database.
- Multi-user concurrency handling.
- Notifications for expiry, low stock, critical actions.

---

## 2. Database Structure (Relational Schema)

### 2.1 Tables Overview
1. **users**
2. **roles**
3. **user_roles**
4. **medicines**
5. **batches**
6. **suppliers**
7. **stock_movements**
8. **sales**
9. **sale_items**
10. **payments**
11. **returns**
12. **return_items**
13. **audit_logs**
14. **notifications**
15. **settings**

---

### 2.2 Table Definitions (Key Fields)

#### users
- id (PK)
- full_name
- email
- phone
- password_hash
- status (active/inactive)
- created_at, updated_at

#### roles
- id (PK)
- name (Admin/Pharmacist/Cashier)
- description

#### user_roles
- user_id (FK users)
- role_id (FK roles)

#### medicines
- id (PK)
- name
- brand
- category
- barcode
- supplier_id (FK suppliers)
- default_price
- created_at, updated_at

#### batches
- id (PK)
- medicine_id (FK medicines)
- batch_no
- expiry_date
- quantity
- purchase_price
- selling_price
- received_date

#### suppliers
- id (PK)
- name
- contact_person
- phone
- email
- address

#### stock_movements
- id (PK)
- medicine_id (FK medicines)
- batch_id (FK batches)
- movement_type (purchase/sale/return/adjustment)
- quantity
- reason
- created_by (FK users)
- created_at

#### sales
- id (PK)
- invoice_no
- customer_name (optional)
- total_amount
- discount_amount
- tax_amount
- net_amount
- created_by (FK users)
- created_at

#### sale_items
- id (PK)
- sale_id (FK sales)
- medicine_id (FK medicines)
- batch_id (FK batches)
- quantity
- unit_price
- total_price

#### payments
- id (PK)
- sale_id (FK sales)
- method (cash/card/mobile)
- amount
- transaction_ref

#### returns
- id (PK)
- sale_id (FK sales)
- reason
- total_refund
- created_by (FK users)
- created_at

#### return_items
- id (PK)
- return_id (FK returns)
- sale_item_id (FK sale_items)
- quantity
- refund_amount

#### audit_logs
- id (PK)
- user_id (FK users)
- action
- module
- description
- timestamp

#### notifications
- id (PK)
- type (expiry/low_stock/system)
- title
- message
- status (unread/read)
- created_at

#### settings
- id (PK)
- key
- value

---

## 3. Workflows

### 3.1 Add Medicine + Batch
1. User opens Medicine Form.
2. Enters medicine details.
3. Adds batch info (batch no, expiry, quantity, price).
4. System creates medicine + batch record.
5. Stock movement recorded (purchase).

### 3.2 POS Sale
1. Cashier scans barcode or searches medicine.
2. Adds items to cart (batch auto-selected based on FEFO).
3. Applies discount/tax.
4. Selects payment method (split supported).
5. Invoice generated and stock reduced.

### 3.3 Returns & Refunds
1. Open sales history.
2. Select invoice → return items.
3. System calculates refund.
4. Stock updated and refund processed.

### 3.4 Expiry & Low Stock Alerts
1. Scheduled job checks batches daily.
2. Flags low/expired.
3. Creates notifications and dashboard alerts.

---

## 4. UI/UX Design System

### 4.1 Design Principles
- Clean, professional, and intuitive.
- Data-dense but readable.
- Prioritize speed for POS workflows.
- Clear alerts and status indicators.

### 4.2 Color & Typography
- Primary: #2F80ED (trustworthy blue)
- Success: #27AE60
- Warning: #F2C94C
- Danger: #EB5757
- Neutral: #F5F7FA background, #1F2937 text
- Font: Inter / Roboto

### 4.3 Components
- Buttons: Primary, secondary, danger.
- Inputs: Search, select, date picker, barcode input.
- Tables: Sticky header, column sorting, row selection.
- Modals: Payment, confirmation, batch details.
- Badges: Low stock, expired, expiring soon.
- Toasts: Success/error/alerts.

---

## 5. Figma Frame Structure (Visual Tree)
```
📁 PHARMACY-WEB-UI
├── Auth
│    └── Login
├── Dashboard
│    └── Dashboard-Main
├── Medicines
│    ├── Medicine-List
│    └── Medicine-Form
├── Inventory
│    └── Stock-Management
├── Sales
│    └── POS
├── Reports
│    └── Reports-Analytics
├── Users
│    └── User-Management
├── Settings
│    └── Profile
└── Notifications
     └── Alerts-Management
```

---

## 6. Dashboard Layout

**Top Summary Cards**
- Total Stock Items
- Low Stock Medicines
- Expiring Soon
- Today’s Sales

**Graphs**
- Sales trend (line chart)
- Top-selling medicines (bar chart)
- Stock status distribution (pie chart)

**Quick Actions**
- Add Medicine
- Create Bill
- Stock Adjustment
- View Reports

---

## 7. Security & Compliance
- Role-based access control.
- Activity logs for audits.
- Strong password policies.
- Data backup and restore.

---

## 8. Implementation Notes
- Frontend: React/Vue with component library (e.g., MUI/Ant).
- Backend: Node.js (Express) or Django.
- Database: PostgreSQL/MySQL.
- Barcode scanning: Use web barcode APIs or scanner input.
- Reporting: Export via server-side PDF/Excel generation.

---

## 9. Deliverables Checklist
- Complete UI/UX screens (Figma frames).
- All CRUD forms for medicines, users, stock.
- POS flow with invoice and receipt.
- Reports with filters and exports.
- Alerts and notifications.
- Audit logs and permissions management.

---

**This blueprint provides everything needed to build the system end-to-end, from database design to UX flow and UI structure.**
