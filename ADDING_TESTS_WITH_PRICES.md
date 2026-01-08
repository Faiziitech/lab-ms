# Adding Tests with Prices - User Guide

## Overview
Now when you create a test, you must specify a price (in Rs). This price will automatically be used when you select that test in an invoice.

## How to Add a Test with Price

### Step 1: Navigate to Tests Page
- Click **🧪 Tests** in the sidebar

### Step 2: Click Create Test Button
- Click **+ New Test** button in the top right

### Step 3: Fill in Test Details
A modal will open with the following fields:

```
Patient: [Select patient ▼]
Test Name: [Enter test name]
Price (Rs): [Enter price]
Status: [received/in_progress/completed]
```

### Step 4: Enter Required Information

**Patient** (Required)
- Select which patient this test is for
- Choose from dropdown

**Test Name** (Required)
- Enter name of the test
- Example: "Blood Test", "X-Ray", "Ultrasound"

**Price** (Required) ⭐ NEW
- Enter price in Rupees
- Must be greater than 0
- Can use decimals (e.g., 500.50)
- This price will appear in invoices

**Status** (Optional)
- Received (default)
- In Progress
- Completed

### Step 5: Create Test
- Click **Create Test** button
- Test is saved with price

### Example

```
Patient: John Doe
Test Name: Blood Test
Price (Rs): 500
Status: Received

→ TEST CREATED ✓
```

---

## Viewing Tests with Prices

### Tests Page Display

After creating tests, you'll see them in the Tests table with prices:

```
┌────────────────────────────────────────────────────────┐
│ Sample ID  │ Test Name      │ Status   │ Price   │ ... │
├────────────────────────────────────────────────────────┤
│ SMP-12345  │ Blood Test     │ Received │ Rs 500  │     │
│ SMP-12346  │ X-Ray          │ Received │ Rs 1500 │     │
│ SMP-12347  │ Ultrasound     │ Received │ Rs 2000 │     │
└────────────────────────────────────────────────────────┘
```

---

## Using Test Prices in Invoices

### When Creating Invoice

Once you've created tests with prices, when you create an invoice:

1. **Click + Create Invoice**
2. **Select Patient**
3. **Click Invoice Items section**
4. **Select test from dropdown** → Prices auto-fill!

```
Test Dropdown Options:
- Blood Test (Rs 500)
- X-Ray (Rs 1500)
- Ultrasound (Rs 2000)
```

### How It Works

```
Tests with Prices          Invoice Creation
─────────────────          ────────────────
Blood Test → Rs 500   →    Select "Blood Test"
X-Ray → Rs 1500       →    Qty: 2 → Total: 3000
Ultrasound → Rs 2000  →    Select "X-Ray"
                           Qty: 1 → Total: 1500

                     ↓
                FINAL INVOICE
                ─────────────
                Blood Test (2x) - Rs 1000
                X-Ray (1x) - Rs 1500
                ─────────────
                Total: Rs 2500
```

---

## Important Notes

### ✅ Do's
- ✓ Enter price when creating test
- ✓ Use realistic prices for tests
- ✓ Update price if test costs change
- ✓ Check price displays in invoices

### ❌ Don'ts
- ✗ Leave price empty (required field)
- ✗ Use negative prices
- ✗ Use price of 0 (must be > 0)
- ✗ Forget that price is mandatory

---

## Common Scenarios

### Scenario 1: Create Basic Blood Test
```
Patient: Ahmed Ali
Test Name: CBC (Complete Blood Count)
Price (Rs): 800
Status: Received
→ TEST CREATED
```

### Scenario 2: Create Premium Ultrasound
```
Patient: Sarah Khan
Test Name: Ultrasound - Full Body
Price (Rs): 2500
Status: In Progress
→ TEST CREATED
```

### Scenario 3: Create Multiple Tests for One Patient
```
Patient: Ali Hassan

Test 1:
- Name: Blood Test
- Price: 500
- Status: Received

Test 2:
- Name: X-Ray
- Price: 1500
- Status: Received

Test 3:
- Name: Thyroid Test
- Price: 1200
- Status: In Progress

→ ALL TESTS CREATED
```

---

## Price Examples

### Lab Test Prices (in Rs)
- Blood Test: 300-500
- X-Ray: 1000-1500
- Ultrasound: 1500-2500
- CT Scan: 4000-6000
- Thyroid Test: 800-1200
- Lipid Profile: 600-900
- ECG: 500-800

---

## What Happens with the Price

### When Test is Created
✓ Price is stored in test data
✓ Price displays in Tests table
✓ Price is saved to browser storage

### When Test is Selected in Invoice
✓ Price automatically loads
✓ Unit price shows in invoice item
✓ Price used for calculations

### When Invoice is Created
✓ Price is recorded with the invoice
✓ Price appears on printed invoice
✓ Price included in downloaded file

### When Invoice is Printed/Downloaded
✓ Shows test name
✓ Shows unit price (Rs)
✓ Shows quantity
✓ Shows line total (price × qty)

---

## Updating Prices

### Current Limitation
Prices cannot be edited on existing tests yet.

### Workaround
If you need to change a test price:
1. Create a new test with the new price
2. Use new test for future invoices
3. Old test will still work for existing invoices

---

## Data Stored

### For Each Test
```
{
  id: "123456789",
  sample_id: "SMP-12345",
  name: "Blood Test",
  test_name: "Blood Test",
  price: 500,                    ← ✨ NEW
  patient_id: "p1",
  patient_name: "John Doe",
  status: "received"
}
```

---

## Quick Reference

| Task | Steps |
|------|-------|
| Create test | Click Tests → + New Test → Fill form → Create |
| View tests | Click Tests → See all in table |
| See price | Look at Price column in Tests table |
| Use in invoice | Create Invoice → Add Items → Select test → Price auto-loads |
| Print invoice | View invoice → Click Print → Shows all prices |

---

## FAQ

**Q: Do I have to enter a price?**
A: Yes, price is now required when creating a test.

**Q: Can I change the price after creating the test?**
A: Not yet (coming in future). Create new test with new price if needed.

**Q: What if I don't know the exact price?**
A: Enter your best estimate. You can create a new test if the price changes.

**Q: Will the price affect existing invoices?**
A: No. Each invoice saves the price at the time of creation.

**Q: Can tests have decimal prices?**
A: Yes! Example: 500.50 or 1250.75

**Q: What's the minimum price?**
A: Must be greater than 0 (can't be 0 or negative)

**Q: Are prices in Pakistani Rupees?**
A: Yes, all prices are in Rs (Pakistani Rupees)

---

## Workflow Example

### Complete Invoice Creation with Prices

```
STEP 1: CREATE TESTS WITH PRICES
┌──────────────────────────────────────────┐
│ Tests Page                               │
│ + New Test                               │
│                                          │
│ Test 1: Blood Test @ Rs 500              │
│ Test 2: X-Ray @ Rs 1500                  │
│ Test 3: Ultrasound @ Rs 2000             │
└──────────────────────────────────────────┘
                    ↓
STEP 2: CREATE INVOICE WITH TESTS
┌──────────────────────────────────────────┐
│ Create Invoice                           │
│ Patient: John Doe                        │
│                                          │
│ Add Items:                               │
│ + Blood Test → Rs 500 (auto-filled)      │
│   Qty: 2 → Line Total: 1000              │
│ + X-Ray → Rs 1500 (auto-filled)          │
│   Qty: 1 → Line Total: 1500              │
│ + Ultrasound → Rs 2000 (auto-filled)     │
│   Qty: 1 → Line Total: 2000              │
│                                          │
│ Subtotal: 4500                           │
│ Discount: 500                            │
│ Total: 4000                              │
└──────────────────────────────────────────┘
                    ↓
STEP 3: INVOICE CREATED
✓ Invoice INV-12345678 created
✓ Contains all test items with prices
✓ Ready to print or download
```

---

## Summary

✨ **What's New:**
- Price field is now required when creating tests
- Prices display in Tests table
- Prices auto-populate in invoices
- Invoices show itemized breakdown with prices

✅ **Benefits:**
- Professional invoicing with test prices
- Automatic price calculation
- No manual price entry needed
- Clear billing records

🎯 **Next Steps:**
1. Go to Tests page
2. Create some tests with prices
3. Create invoice and select tests
4. Watch prices auto-fill in items!
