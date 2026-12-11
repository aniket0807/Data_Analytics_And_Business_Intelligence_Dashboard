# BI Dashboard Project Documentation

## 1. Project overview

This repository contains a full-stack Business Intelligence (BI) dashboard built as a Codec Technologies internship project. The application is designed to help users analyze sales data visually through KPIs, charts, and sortable product tables.

The project combines:
- A React + Vite frontend for the user interface
- An Express.js backend for API routes and business logic
- A PostgreSQL database (via Supabase) for persistent storage
- CSV/Excel import workflows and export workflows for reporting

The app allows users to:
- Review sales performance through KPI cards
- Visualize revenue trends over time
- Compare sales by category and region
- Explore top-performing products
- Filter the dashboard by date, category, and region
- Import custom business data from files or public URLs
- Export filtered data as CSV or PDF reports

---

## 2. Business purpose

The system is intended to simulate a lightweight BI dashboard for an e-commerce or retail business. It focuses on business questions such as:
- How much revenue did the business generate?
- How many orders were placed?
- What is the average order value?
- Which category is contributing the most revenue?
- Which regions are performing best?
- Which products are driving sales the most?

In practical terms, the app is useful for small business owners, analysts, or internship-level project demonstrations that require actionable reporting from structured sales data.

---

## 3. Core features

### 3.1 Dashboard analytics
The dashboard includes the following widgets:
- Total revenue
- Total orders
- Average order value
- Top category
- Growth percentage
- Revenue trend chart
- Revenue by region chart
- Sales by category chart
- Top 10 products table

These widgets are computed from the database and can be filtered dynamically.

### 3.2 Filters
The filter bar supports:
- Start date
- End date
- Category
- Region

Filters are applied across all chart widgets and exported reports so that the dashboard remains consistent.

### 3.3 Data import
The app supports importing sales data from:
- CSV files
- Excel (.xlsx/.xls) files
- Public CSV URLs

The import logic validates required fields and automatically groups rows into orders based on customer, date, and region.

### 3.4 Data export
Users can export:
- CSV data files based on the current filter state
- PDF summary reports containing key metrics and top products

### 3.5 Light/dark mode
The UI supports theme toggling and persists the user's preference in local storage.

### 3.6 Customizable widgets
The dashboard allows users to toggle which widgets are visible and save that preference in browser storage.

---

## 4. Tech stack

### Frontend
- React 18
- Vite 6
- React Router DOM
- Tailwind CSS
- Recharts
- Axios

### Backend
- Node.js
- Express.js
- PostgreSQL client (`pg`)
- Multer (file uploads)
- CSV parser
- ExcelJS
- PDFKit
- CORS
- Dotenv

### Database
- PostgreSQL via Supabase

### Development tools
- Nodemon (backend dev server)
- PostCSS / Autoprefixer / Tailwind for styling

---

## 5. Project architecture

The project is split into two independent apps:
- `client/` → frontend React application
- `server/` → backend API application

### 5.1 Frontend architecture
The frontend uses a component-driven structure:
- `App.jsx` manages routing and global theme state
- Pages include `Dashboard`, `Products`, and `Import`
- Reusable UI components include cards, tables, sidebars, filters, and import forms
- Chart components render data using Recharts

### 5.2 Backend architecture
The backend uses Express routes and controller modules:
- Route files define API endpoints
- Controller files contain database query logic
- Middleware handles file uploads
- Database connection is centralized in `server/db.js`

### 5.3 Data flow
1. The frontend sends requests to the backend through Axios.
2. The backend reads/writes data from PostgreSQL.
3. The dashboard pages render charts and tables from the API response.
4. Import requests parse the uploaded file or fetched URL and insert data into the database.
5. Exports generate CSV/PDF using the current filter state.

---

## 6. Repository structure

```text
BI-Dashboard/
├── client/
│   ├── src/
│   │   ├── api/
│   │   │   └── client.js
│   │   ├── components/
│   │   │   ├── charts/
│   │   │   │   ├── CategoryBarChart.jsx
│   │   │   │   ├── RegionDonutChart.jsx
│   │   │   │   └── RevenueLineChart.jsx
│   │   │   ├── FilterBar.jsx
│   │   │   ├── ImportFromUrl.jsx
│   │   │   ├── ImportHistory.jsx
│   │   │   ├── ImportUpload.jsx
│   │   │   ├── KpiCard.jsx
│   │   │   ├── ProductTable.jsx
│   │   │   └── Sidebar.jsx
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Import.jsx
│   │   │   └── Products.jsx
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   ├── postcss.config.js
│   ├── tailwind.config.js
│   └── vite.config.js
├── server/
│   ├── controllers/
│   │   ├── analytics.controller.js
│   │   ├── export.controller.js
│   │   └── import.controller.js
│   ├── middleware/
│   │   └── upload.js
│   ├── routes/
│   │   ├── analytics.routes.js
│   │   ├── export.routes.js
│   │   └── import.routes.js
│   ├── db.js
│   ├── index.js
│   ├── package.json
│   ├── package-lock.json
│   ├── schema.sql
│   ├── seed.js
│   └── uploads/
├── README.md
└── PROJECT_DOCUMENTATION.md
```

---

## 7. Database design

The database schema is defined in `server/schema.sql`.

### 7.1 Tables

#### `products`
Purpose: Stores product catalog information.

Columns:
- `id` (SERIAL, primary key)
- `name` (TEXT, required)
- `category` (TEXT, required)
- `price` (NUMERIC(10,2), required)

#### `orders`
Purpose: Stores each order as a business transaction.

Columns:
- `id` (SERIAL, primary key)
- `customer_name` (TEXT, required)
- `order_date` (DATE, required)
- `total_amount` (NUMERIC(10,2), required)
- `region` (TEXT, required)

#### `order_items`
Purpose: Stores line items for each order.

Columns:
- `id` (SERIAL, primary key)
- `order_id` (INTEGER, foreign key to `orders.id`)
- `product_id` (INTEGER, foreign key to `products.id`)
- `quantity` (INTEGER, required)
- `price` (NUMERIC(10,2), required)

#### `imports`
Purpose: Logs all import operations.

Columns:
- `id` (SERIAL, primary key)
- `filename` (TEXT, required)
- `source_type` (TEXT, required; values include `csv`, `xlsx`, `seed`, `url`)
- `row_count` (INTEGER, required)
- `rows_skipped` (INTEGER, required)
- `status` (TEXT, required; values: `success`, `failed`, `partial`)
- `created_at` (TIMESTAMP, default `NOW()`)

### 7.2 Indexes
The schema creates indexes for:
- Order date lookup
- Region lookup
- Order item relationships
- Product category lookup

### 7.3 Relationships
- One order has many order items
- One product can appear in many order items
- One import record can represent one import operation

---

## 8. Backend modules and responsibilities

### 8.1 `server/index.js`
Main server entry point.

Responsibilities:
- Loads environment variables
- Creates Express app
- Enables CORS
- Mounts route modules
- Handles global errors
- Starts the HTTP server on the configured port

### 8.2 `server/db.js`
Database connection module.

Responsibilities:
- Creates a PostgreSQL connection pool
- Reads `DATABASE_URL` from the environment
- Applies SSL settings for Supabase by detecting Supabase connection strings

### 8.3 `server/seed.js`
Synthetic data generator.

Responsibilities:
- Creates tables from `schema.sql` if needed
- Clears existing data
- Inserts sample products and synthetic orders
- Inserts related order items
- Logs a seed import entry

This script is used to populate the database with example data so the dashboard has visible charts immediately.

### 8.4 `server/middleware/upload.js`
File upload middleware.

Responsibilities:
- Stores uploaded files in `server/uploads/tmp`
- Accepts `.csv`, `.xlsx`, and `.xls`
- Limits uploads to 5MB

---

## 9. Backend routes and API endpoints

All backend endpoints are mounted under `/api`.

### 9.1 Analytics endpoints

#### `GET /api/kpis`
Returns KPI values based on current filters.

Response fields:
- `totalRevenue`
- `totalOrders`
- `avgOrderValue`
- `topCategory`
- `growthPct`

#### `GET /api/revenue-trend`
Returns daily or monthly revenue trend data.

#### `GET /api/sales-by-category`
Returns revenue and units by category.

#### `GET /api/sales-by-region`
Returns revenue and orders by region.

#### `GET /api/top-products`
Returns top products ranked by revenue.

Supports optional query parameters:
- `startDate`
- `endDate`
- `category`
- `region`
- `limit`

#### `GET /api/filter-options`
Returns all categories and regions from the current dataset, used to populate dropdown filters.

### 9.2 Import endpoints

#### `POST /api/import`
Accepts a multipart file upload and imports it into the database.

Supported file types:
- `.csv`
- `.xlsx`
- `.xls`

#### `POST /api/import-url`
Accepts a public URL pointing to a CSV file and imports it.

#### `GET /api/imports`
Returns recent import history.

### 9.3 Export endpoints

#### `GET /api/export`
Exports the currently filtered dataset as CSV.

#### `GET /api/export/pdf`
Exports a PDF summary report for the current filters.

---

## 10. Import workflow details

The import workflow is one of the most important parts of the system.

### 10.1 Expected input format
The app expects rows with the following flattened columns:
- `customer_name`
- `order_date`
- `region`
- `category`
- `product_name`
- `price`
- `quantity`

Each row represents one product line in an order.

### 10.2 Validation
The backend validates each row and flags it as invalid if required fields are missing or malformed.

The `validateRow` function checks that:
- `customer_name` is present
- `order_date` is a valid date
- `price` is numeric
- `quantity` is numeric
- `product_name` is present
- `category` is present
- `region` is present

### 10.3 Header normalization
Uploaded rows are normalized by converting headers to lowercase and replacing whitespace with underscores. This makes the import logic robust against minor formatting differences.

### 10.4 Grouping into orders
Rows that share the same:
- customer name
- order date
- region

are grouped into a single order. This is a design decision that models one order containing multiple product line items.

### 10.5 Product handling
For each grouped order:
- If a product with the same name and category already exists, it is reused
- Otherwise, a new product row is inserted

### 10.6 Import logging
Every import creates an entry in the `imports` table summarizing:
- filename or URL
- source type
- row count
- rows skipped
- status

### 10.7 Import from URL
The URL import flow:
- Validates the URL
- Ensures the URL uses `http` or `https`
- Fetches the content with a timeout
- Enforces a 5MB size limit
- Parses the CSV and inserts rows into the database

---

## 11. Export workflow details

### 11.1 CSV export
The CSV export query joins:
- `orders`
- `order_items`
- `products`

It returns a flattened sales table with fields such as:
- `order_id`
- `customer_name`
- `order_date`
- `region`
- `product_name`
- `category`
- `quantity`
- `price`
- `line_total`

### 11.2 PDF export
The PDF export generates a summary report that includes:
- Report title
- Timestamp
- Total revenue
- Total orders
- Average order value
- Revenue by category
- Top 10 products by revenue

The PDF is built using PDFKit and streamed directly to the browser.

---

## 12. Frontend pages

### 12.1 Dashboard page (`client/src/pages/Dashboard.jsx`)
Purpose: Main analytics screen.

Responsibilities:
- Loads KPI data
- Loads all chart datasets
- Applies current filters
- Lets users customize widget visibility
- Offers CSV/PDF export buttons

### 12.2 Products page (`client/src/pages/Products.jsx`)
Purpose: Product-level analysis screen.

Responsibilities:
- Loads filter options from the backend
- Loads top products based on filters
- Displays a sortable product table

### 12.3 Import page (`client/src/pages/Import.jsx`)
Purpose: Data ingestion screen.

Responsibilities:
- Lets the user switch between file upload and URL import modes
- Loads the import history table
- Refreshes import history after a successful import

---

## 13. Frontend components

### 13.1 `Sidebar.jsx`
Displays app navigation and theme toggle.

### 13.2 `FilterBar.jsx`
Provides date/category/region filters and export buttons.

### 13.3 `KpiCard.jsx`
Renders a single KPI card with a label and value.

### 13.4 `ProductTable.jsx`
Displays product data in a sortable table.

### 13.5 `ImportUpload.jsx`
Provides drag-and-drop or click-to-browse CSV/Excel import UI.

### 13.6 `ImportFromUrl.jsx`
Provides a form for importing from a public CSV URL.

### 13.7 `ImportHistory.jsx`
Displays the recent import history in a table.

### 13.8 Chart components
- `RevenueLineChart.jsx` → line chart for revenue over time
- `RegionDonutChart.jsx` → donut chart for regional revenue
- `CategoryBarChart.jsx` → bar chart for sales by category

---

## 14. Styling and UI conventions

The frontend uses Tailwind CSS with custom theme extensions defined in `client/tailwind.config.js`.

Custom styling conventions include:
- `card` class for the main panel containers
- `stat-figure` class for KPI numbers and monetary values
- Dark mode support using the `dark` class on the root HTML element

The global CSS file (`client/src/index.css`) defines shared UI primitives and a custom scrollbar appearance.

---

## 15. Local setup instructions

### 15.1 Prerequisites
Install:
- Node.js
- npm
- A PostgreSQL-compatible database (Supabase recommended)

### 15.2 Backend setup
1. Move into the `server` folder.
2. Run `npm install`.
3. Copy `.env.example` to `.env`.
4. Fill in the required environment variables.
5. Run `npm run seed` to generate sample data.
6. Start the backend with `npm run dev`.

Expected default backend URL:
- `http://localhost:5000`

### 15.3 Frontend setup
1. Move into the `client` folder.
2. Run `npm install`.
3. Copy `.env.example` to `.env`.
4. Confirm the API URL points to the backend.
5. Start the frontend with `npm run dev`.

Expected default frontend URL:
- `http://localhost:5173`

### 15.4 Database setup
1. Create a Supabase project.
2. Open the SQL editor.
3. Run the SQL from `server/schema.sql`.
4. Copy the database connection string into `server/.env` as `DATABASE_URL`.

---

## 16. Environment variables

### Backend (`server/.env`)
- `DATABASE_URL` → PostgreSQL connection string
- `PORT` → port for Express server (default `5000`)
- `CLIENT_URL` → frontend origin for CORS

### Frontend (`client/.env`)
- `VITE_API_URL` → full backend base URL, usually `http://localhost:5000/api`

---

## 17. Running the project

### Start backend
```bash
cd server
npm install
npm run seed
npm run dev
```

### Start frontend
```bash
cd client
npm install
npm run dev
```

The frontend should be available at:
- `http://localhost:5173`

The backend health check endpoint:
- `http://localhost:5000/health`

---

## 18. Deployment notes

### Backend deployment
Recommended target: Render.

Typical deployment steps:
1. Push the repository to GitHub.
2. Create a new web service in Render.
3. Set the root directory to `server`.
4. Use `npm install` as the build command.
5. Use `npm start` as the start command.
6. Add environment variables for `DATABASE_URL`, `PORT`, and `CLIENT_URL`.

### Frontend deployment
Recommended target: Vercel.

Typical deployment steps:
1. Create a new Vercel project.
2. Set the root directory to `client`.
3. Use the Vite preset.
4. Add `VITE_API_URL` pointing to the deployed backend URL.

### Important deployment caveat
Because the app uses CORS, `CLIENT_URL` on the backend must match the deployed frontend origin exactly for browser requests to succeed.

---

## 19. Important implementation notes

### 19.1 Filter consistency
Filters are built centrally in the backend controller logic so every chart and export endpoint uses the same WHERE clauses.

### 19.2 Data normalization
Header names are normalized and validated before import to reduce failure due to inconsistent CSV formatting.

### 19.3 Order grouping logic
Rows are grouped by customer/date/region instead of being treated as independent orders. This allows the app to represent one order with multiple product lines.

### 19.4 Local storage persistence
The dashboard widget visibility and dark mode preference are both stored in the browser, which makes the UI feel more personalized.

### 19.5 Seeded demo data
The app is designed to work even before a real dataset is imported. The seed script creates sample data automatically.

---

## 20. What this project demonstrates

This project demonstrates several practical full-stack development capabilities:
- Building a React dashboard UI
- Designing a REST API with Express
- Connecting React to a Node backend
- Using PostgreSQL with a real schema and indexes
- Handling file uploads and parsing CSV/Excel data
- Generating reports in CSV and PDF formats
- Managing frontend state and persistence in the browser
- Creating a complete project structure suitable for internship or portfolio purposes

---

## 21. Possible enhancements

The current project is functional, but there are several potential improvements for future versions:
- User authentication and role-based access
- Drag-and-drop column mapping for mismatched imported headers
- Advanced filtering and multi-select filters
- More chart types (stacked bars, scatter plots, etc.)
- Pagination and search for large datasets
- Better import error reporting with row-level diagnostics
- Admin dashboard for user management and import settings

---

## 22. Summary

The BI Dashboard project is a complete mini analytics platform that demonstrates how a business can collect sales data, analyze it through visual charts and KPIs, import external data, and export reports. It is designed to be simple enough for an internship project while still showing the structure of a real-world full-stack reporting application.

The project is especially useful for learning or demonstrating:
- Frontend-backend integration
- Database-backed analytics
- File import processing
- Report generation
- Modern React UI patterns

---

## 23. Quick reference

### Main entry points
- Frontend entry: `client/src/main.jsx`
- App router: `client/src/App.jsx`
- Backend entry: `server/index.js`
- Database schema: `server/schema.sql`
- Seed script: `server/seed.js`

### Main routes
- Dashboard: `/`
- Products: `/products`
- Import: `/import`

### Main backend paths
- Analytics: `/api/kpis`, `/api/revenue-trend`, `/api/sales-by-category`, `/api/sales-by-region`, `/api/top-products`
- Import: `/api/import`, `/api/import-url`, `/api/imports`
- Export: `/api/export`, `/api/export/pdf`
