# Invoice Items - Quick Reference Card

## Creating an Invoice in 5 Steps

### 1️⃣ Open Create Invoice
- Click **Invoices** in sidebar
- Click **+ Create Invoice** button

### 2️⃣ Select Patient
- Choose patient from dropdown
- *Required field*

### 3️⃣ Add Test Items
```
Step A: Select test from dropdown
Step B: Click [Add] button
Step C: Item appears in your list
Repeat for each test needed
```

### 4️⃣ Adjust Quantities & Discount
```
Quantity: Click field to edit (1-10 per test)
Discount: Enter amount (optional)
```

### 5️⃣ Create Invoice
- Review total amount
- Click **Create Invoice** button
- Done! Invoice is saved

---

## Item Management in Modal

| Action | How | Result |
|--------|-----|--------|
| **Add Item** | Select test + [Add] | Item appears with auto price |
| **Change Qty** | Click qty field + enter | Total updates instantly |
| **Remove Item** | Click ✕ button | Item deleted, totals update |
| **Apply Discount** | Enter amount | Total recalculates |

---

## Total Calculation

```
FORMULA:
═══════
Subtotal = All (Unit Price × Quantity)
Total = Subtotal - Discount

EXAMPLE:
════════
Test 1: 500 × 2 = 1000
Test 2: 1500 × 1 = 1500
─────────────────────
Subtotal:     2500
Discount:    -500
Total:       2000
```

---

## Invoice Details View

After creating, when you **View** an invoice:

| Information | Shows |
|------------|-------|
| Invoice Items | List: "Test Name (Qty) - Rs Amount" |
| Subtotal | Sum of all line totals |
| Discount | Amount deducted |
| Total | Final invoice amount |
| Paid | Amount already paid |
| Balance | Amount still due |

---

## Print & Download Options

### 🖨️ Print Invoice
- Opens formatted print view
- Professional table layout
- Choose: Print or Save as PDF
- Perfect for patient records

### 💾 Download Invoice
- Saves as text file (.txt)
- Works in any text editor
- Ready to email or archive
- Format: INV-12345678.txt

---

## Validation Rules

❌ **Cannot Create Without:**
- Patient selected
- At least 1 item added
- Total > 0 (discount can't exceed subtotal)

⚠️ **Item Rules:**
- Quantity: 1-10 per item
- No duplicate items
- Prices auto from catalog
- Can't override unit prices

---

## Common Tasks

### Add 2x Blood Tests
1. Select "Blood Test"
2. Click [Add]
3. Click quantity field
4. Change 1 → 2
5. Confirm

### Give 10% Discount
1. Calculate: Total × 0.10
2. Enter in Discount field
3. Total auto-updates

### Remove Wrong Item
1. Find item in list
2. Click ✕ button
3. Item removed instantly

### Print Professional Invoice
1. View invoice
2. Click [🖨️ Print]
3. Choose print or save PDF
4. Done!

---

## Invoices Page - After Creation

| Column | Info | Use |
|--------|------|-----|
| **Invoice #** | INV-12345678 | Reference number |
| **Patient** | John Doe | Who invoice is for |
| **Total** | Rs 4000 | Invoice amount |
| **Paid** | Rs 1000 | Amount received |
| **Status** | Unpaid/Partial/Paid | Payment status |
| **View** | Button | See details |

---

## Invoice Status

| Status | Means |
|--------|-------|
| **Unpaid** | Nothing paid (Balance = Total) |
| **Partial** | Some paid (0 < Paid < Total) |
| **Paid** | Fully paid (Paid = Total) |

---

## Tips & Tricks

✅ **Pro Tips:**
- Add all tests at once, then edit quantities
- Use discount for package deals
- Print invoices for patient records
- Download for email delivery

⚡ **Speed Tips:**
- Quantity auto-focuses (1-10 range)
- Prices pull automatically
- Totals update in real-time
- No refresh needed

🎯 **Best Practices:**
- Review before creating
- Print important invoices
- Keep download copies
- Record payments promptly

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| Tab | Move to next field |
| Enter | Confirm quantity change |
| Escape | Close modal |
| Ctrl+P | Print (after opening) |
| Ctrl+S | Download (browser save) |

---

## Troubleshooting Quick Fix

| Problem | Solution |
|---------|----------|
| Test not showing | Refresh page, check if test exists |
| Can't add item | Select test first, don't add duplicates |
| Totals wrong | Check discount amount |
| Won't save | Add at least 1 item, select patient |
| Print won't open | Check pop-up blocker settings |

---

## Invoice Data Saved

✓ Patient name
✓ All test items with quantities
✓ Unit prices (from catalog)
✓ Line totals (auto calculated)
✓ Subtotal & discount
✓ Invoice total
✓ Date created
✓ Status (Unpaid/Partial/Paid)
✓ Unique invoice number

---

## Invoice Items Limits

| Limit | Value | Notes |
|-------|-------|-------|
| Max items per invoice | Unlimited | Add as many tests as needed |
| Max qty per item | 10 | Can't exceed 10 units |
| Min qty per item | 1 | Must have at least 1 |
| Min discount | 0 | Optional |
| Max discount | Subtotal | Can't exceed total |

---

## File Formats

### 📄 Print Format
- Emailable: No
- Professional: Yes
- Editable: No (unless PDF editor)
- Size: ~50KB

### 📋 Download Format
- Emailable: Yes
- Professional: Yes (ASCII art)
- Editable: Yes (text editor)
- Size: ~2KB

---

## Related Features

- ✅ Print/Save invoices (from previous update)
- ✅ Record payments on invoices
- ✅ Filter invoices by patient or number
- ✅ View invoice payment status
- 🔜 Invoice templates (planned)
- 🔜 Email invoices (planned)

---

## Getting Help

📖 **Documentation:**
- INVOICE_ITEMS_GUIDE.md - Detailed guide
- INVOICE_ITEMS_VISUAL_GUIDE.md - Visual examples
- README.md - App overview

❓ **Common Questions:**
- Q: Can I edit an invoice? A: No, create new one
- Q: Can I use custom prices? A: No, auto from catalog
- Q: Can I add notes? A: Not yet (future feature)
- Q: Can I use decimals in qty? A: No, whole numbers only

---

**Created:** January 8, 2024
**Feature:** Invoice Items System v1.0
**Status:** ✅ Ready to Use
