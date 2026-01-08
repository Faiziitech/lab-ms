# Invoice Items Feature Guide

## Overview
The Laboratory Management System now supports creating invoices with itemized line items. Each invoice can include multiple tests with quantities and unit prices, providing detailed billing information.

## New Features

### 1. **Add Test Items to Invoices**
When creating an invoice, you can now:
- Add multiple test items from your test catalog
- Specify quantity for each test
- Automatically calculate line totals
- View subtotal with automatic discount calculation

### 2. **Itemized Invoice Details**
Invoice details now show:
- Complete list of tests included
- Quantity for each test
- Unit price for each test
- Line total for each test
- Subtotal, discount, and final total breakdown

### 3. **Enhanced Invoice Documents**
Both printed and downloaded invoices now include:
- Complete itemized list of all tests
- Professional table format in print view
- Detailed breakdown in text downloads
- Improved financial summary

## How to Create an Invoice with Items

### Step-by-Step Process

1. **Navigate to Invoices Page**
   - Click on "Invoices" in the sidebar
   - Click the "+ Create Invoice" button

2. **Select Patient**
   - Choose a patient from the dropdown
   - This is required for the invoice

3. **Add Test Items**
   - In the "Invoice Items" section, select a test from the dropdown
   - Click the "Add" button to add it to the invoice
   - The test appears in your items list

4. **Adjust Quantities**
   - For each item, you can change the quantity (1-10)
   - Click on the quantity field to edit
   - Total updates automatically

5. **Remove Items (if needed)**
   - Click the "✕" button on any item to remove it
   - Item is removed from the invoice

6. **Apply Discount (optional)**
   - Enter discount amount in the "Discount" field
   - Total is recalculated automatically

7. **Review and Create**
   - Check the final total in the summary
   - Click "Create Invoice" to save

### Example Invoice Creation

```
Patient: John Doe
Items:
  - Blood Test (1x) @ Rs 500 = Rs 500
  - X-Ray (1x) @ Rs 1500 = Rs 1500
  - Ultrasound (2x) @ Rs 2000 = Rs 4000

Subtotal: Rs 6000
Discount: Rs 500
Total: Rs 5500
```

## Invoice Items Details

### Item Information Stored

Each invoice item includes:
- **Test ID** - Unique identifier for the test
- **Test Name** - Name of the test (e.g., "Blood Test", "X-Ray")
- **Unit Price** - Price per unit from the test catalog
- **Quantity** - Number of tests ordered (1-10)
- **Line Total** - Unit Price × Quantity

### Viewing Invoice Items

When you view an invoice:

**In Modal (Details View):**
- Shows clean list of all items
- Format: "Test Name (Qty) - Rs Amount"
- Example: "Blood Test (2x) - Rs 1000"

**In Printed Invoice:**
- Professional table format
- Columns: Test Name | Qty | Unit Price | Total
- Subtotal and discount breakdown
- Clear financial summary

**In Downloaded File:**
- Readable text format
- Each item on separate line
- Shows calculation: Qty × Unit Price = Line Total
- Complete invoice summary

## Invoice Totals Calculation

### How Totals are Calculated

```
SUBTOTAL = SUM of all (Unit Price × Quantity)
DISCOUNT = Amount entered (optional)
TOTAL = SUBTOTAL - DISCOUNT
```

### Example Calculation

```
Test 1: Blood Test
  Unit Price: Rs 500
  Quantity: 2
  Line Total: 500 × 2 = Rs 1000

Test 2: X-Ray
  Unit Price: Rs 1500
  Quantity: 1
  Line Total: 1500 × 1 = Rs 1500

Subtotal: Rs 1000 + Rs 1500 = Rs 2500
Discount: Rs 500
Total: Rs 2500 - Rs 500 = Rs 2000
```

## Managing Invoice Items

### Adding Items
- Select test from dropdown
- Click "Add" button
- Item appears in list with current unit price

### Editing Quantities
- Click quantity field (shows current number)
- Enter new quantity (1-10)
- Total updates automatically

### Removing Items
- Click "✕" button on item
- Item is removed from invoice
- Totals recalculate

### Maximum Quantities
- Maximum quantity per item: 10
- Minimum quantity per item: 1
- No duplicate items allowed (select different quantity instead)

## Invoice Documents

### Print View Features
- Professional invoice layout
- Itemized table with all tests
- Financial summary section
- Payment status and date
- Print-optimized formatting
- Save as PDF option through browser

### Download Features
- Text file format (.txt)
- Contains all itemized details
- Readable in any text editor
- Shareable via email
- No special software required

## Pricing Information

### Unit Prices
- Automatically pulled from test catalog
- Updated when test prices change
- Cannot be overridden per invoice (uses current test price)

### Discount Options
- Optional per invoice
- Applied to subtotal
- Reduces total amount due
- Useful for bulk orders or special offers

## Technical Details

### Data Structure

Each invoice now contains:

```javascript
invoice = {
  id: "1234567890",
  invoice_number: "INV-12345678",
  patient_id: "p1",
  patient_name: "John Doe",
  items: [
    {
      test_id: "t1",
      test_name: "Blood Test",
      unit_price: 500,
      quantity: 2,
      line_total: 1000
    }
  ],
  subtotal: 2500,
  discount: 500,
  total: 2000,
  amount_paid: 0,
  status: "unpaid",
  created_at: "2024-01-08T10:30:00Z"
}
```

### New Functions Added

1. **`addInvoiceItem()`**
   - Adds selected test to items list
   - Prevents duplicates
   - Validates test selection

2. **`renderInvoiceItemsList()`**
   - Renders items display
   - Shows test name, price, and quantity
   - Provides edit/delete buttons

3. **`updateItemQuantity(index, quantity)`**
   - Updates quantity for specific item
   - Limits to 1-10 range
   - Recalculates totals

4. **`removeInvoiceItem(index)`**
   - Removes item from list by index
   - Updates display

5. **`updateInvoiceTotal()`**
   - Calculates subtotal and total
   - Updates display values
   - Called on any change

## Backward Compatibility

### Old Invoices
- Previously created invoices may not have items
- Still function normally for payment tracking
- Can still be printed and downloaded
- Shows total amount without itemization

### New Features
- All new invoices use items system
- Provides better billing detail
- More professional invoice documents

## Troubleshooting

### Cannot Add Item
- **Error: "Please select a test"**
  - Select a test from the dropdown first
  - Try refreshing if test list is empty

- **Error: "This test is already added"**
  - Test already in items list
  - Change quantity instead of adding duplicate
  - Remove and re-add to change quantity

### Invoice Won't Save
- **Error: "Please add at least one item"**
  - Add at least one test item
  - Cannot create empty invoices

- **Error: "Invoice total must be greater than 0"**
  - Discount exceeds subtotal
  - Reduce discount or check items

- **Error: "Please select a patient"**
  - Select a patient from dropdown
  - Patient is required

### Totals Not Updating
- Close and reopen the create modal
- Try adding/removing an item to refresh
- Check browser console for errors

## Best Practices

1. **Organize Tests**
   - Add related tests together
   - Use consistent quantities
   - Apply discounts for bulk orders

2. **Review Before Saving**
   - Check all items are correct
   - Verify quantities
   - Confirm discount amount
   - Review total

3. **Document Invoices**
   - Print or download important invoices
   - Keep records for compliance
   - Use for patient records

4. **Payment Tracking**
   - Record payments promptly
   - Invoice status updates automatically
   - View balance due easily

## Future Enhancements

Possible improvements:
- Custom item prices per invoice
- Bulk quantity discounts
- Tax calculation
- Item descriptions/notes
- Recurring invoices
- Multi-currency support
- Invoice templates
