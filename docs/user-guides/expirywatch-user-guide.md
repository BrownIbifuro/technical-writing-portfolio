
# ExpiryWatch User Guide

This guide explains how Inventory Managers and Floor Staff can use ExpiryWatch to manage product catalogues and look up products using barcode scanning.

**Audience:** Inventory Managers and Floor Staff

## 1. Understanding Your Access

ExpiryWatch uses role-based permissions. The features available to you depend on your assigned role.

| Feature | Inventory Manager | Floor Staff |
|---|---|---|
| View inventory | Yes | Yes |
| Add, edit and delete inventory | Yes | No |
| Upload product catalogue | Yes | Yes |
| Scan products | Yes | Yes |
| View reports | Yes | No |
| Manage user accounts | No | No |

If you cannot access a feature, check your assigned role with your administrator.

## 2. Upload a Product Catalogue

Use the Catalog Upload feature to add new products or update existing products in bulk.

### Before you begin

Prepare your product catalogue as a CSV file.

The file should contain these columns:

| Column | Required | Description |
|---|---|---|
| `barcode` | Yes | Product barcode. Used to identify and match products. |
| `product_name` | Yes | Name of the product. |
| `sku` | No | Product SKU. Generated automatically if left blank. |
| `category` | No | Product category. |
| `quantity` | No | Product quantity. Defaults to 0 if blank or invalid. |
| `expiry_date` | No | Product expiry date. |

Example CSV:

```csv
barcode,product_name,sku,category,quantity,expiry_date
6001234567890,Whole Milk 1L,,Dairy,24,2026-12-15
```

When the SKU is blank, ExpiryWatch generates one automatically.

### Upload your CSV file

1. Open **Catalog Upload** from the sidebar.
2. Select **Download Template** if you need a correctly formatted CSV example.
3. Drag your CSV file into the upload area, or select **Browse Files**.
4. Select **Upload & Import**.

### Understand the import results

ExpiryWatch processes the file row by row.

- If a barcode already exists, the corresponding product is updated.
- If a barcode is new, a new product is added.
- Rows without a barcode or product name are skipped and listed after the import.

Review any skipped rows, correct the missing information, and upload the corrected rows again.

> **Important:** ExpiryWatch imports CSV files only. Excel files (`.xlsx` and `.xls`) are not imported. Export your spreadsheet as `.csv` before uploading it.

## 3. Scan a Product Barcode

The Scan feature allows you to look up a product or start adding a new product using its barcode.

### Scan using your device camera

1. Open **Scan** from the sidebar.
2. Select **Start Scan**.
3. Point your device camera at the product barcode.
4. Wait for the barcode to be recognised.
5. Choose the appropriate action:
   - **Search Product:** Check whether the product already exists in Inventory.
   - **Add Product:** Create a new product entry.

### Enter a barcode manually

If your device or browser cannot access the camera:

1. Open the **Scan** page.
2. Enter the barcode manually.
3. Continue with the available product lookup or addition action.

## 4. Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| Products are missing after catalogue upload | The uploaded file was an Excel file | Export the spreadsheet as CSV and upload it again. |
| Some catalogue rows were skipped | A row has no barcode or product name | Correct the listed rows and upload them again. |
| The camera does not start | Your device or browser does not support camera access | Enter the barcode manually. |
| You cannot access a feature | Your assigned role does not have permission | Contact your administrator. |

## 5. Important Notes

- Only CSV files are supported for catalogue imports.
- Blank SKUs are generated automatically.
- Blank or invalid quantities are set to zero.
- Existing products are matched using their barcode.
- Your available features depend on your assigned user role.

For account approval, role management, or other administrative tasks, contact your ExpiryWatch administrator.
