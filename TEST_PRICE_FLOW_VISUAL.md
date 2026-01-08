# Test Price Flow - Visual Guide

## Complete Workflow

```
┌────────────────────────────────────────────────────────────┐
│                    START HERE                              │
│                                                             │
│  Go to: Tests Page → Click "+ New Test"                    │
└────────────────────────────────────────────────────────────┘
                             ↓
┌────────────────────────────────────────────────────────────┐
│            CREATE TEST MODAL (NEW)                          │
│                                                             │
│  Patient:    [Select patient ▼]                            │
│  Test Name:  [Enter test name]                             │
│  Price (Rs): [Enter price] ← NEW FIELD!                    │
│  Status:     [received/in_progress/completed]              │
│                                                             │
│  [Cancel]  [Create Test]                                   │
└────────────────────────────────────────────────────────────┘
                             ↓
                  Fields populated:
                  Patient: John Doe
                  Test Name: Blood Test
                  Price: 500
                  Status: Received
                             ↓
                        [Create Test]
                             ↓
┌────────────────────────────────────────────────────────────┐
│             TEST CREATED SUCCESSFULLY                       │
│                                                             │
│  "Test created successfully with price Rs 500.00"          │
│                                                             │
│  TESTS TABLE NOW SHOWS:                                    │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Sample│ Test Name    │ Status  │ Price     │ Actions│  │
│  ├──────────────────────────────────────────────────────┤  │
│  │SMP-123│ Blood Test   │Received │ Rs 500.00 │ Edit  │  │
│  │SMP-124│ X-Ray        │Received │ Rs 1500.00│ Edit  │  │
│  │SMP-125│ Ultrasound   │Received │ Rs 2000.00│ Edit  │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────┘
                             ↓
┌────────────────────────────────────────────────────────────┐
│              NOW CREATE INVOICE                             │
│                                                             │
│  Invoices → "+ Create Invoice"                             │
│                                                             │
│  INVOICE CREATION MODAL:                                   │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Patient: [Select patient ▼]                          │  │
│  │                                                      │  │
│  │ INVOICE ITEMS:                                       │  │
│  │ [Select test ▼]              [Add]                   │  │
│  │                                                      │  │
│  │ When you click dropdown:                             │  │
│  │ Options appear WITH PRICES! ✨                       │  │
│  │ - Blood Test (Rs 500)                                │  │
│  │ - X-Ray (Rs 1500)                                    │  │
│  │ - Ultrasound (Rs 2000)                               │  │
│  │                                                      │  │
│  │ Select: "Blood Test" → [Add]                         │  │
│  │                                                      │  │
│  │ ITEMS LIST:                                          │  │
│  │ Blood Test  Rs 500  [Qty: 1] ✕                       │  │
│  │                                                      │  │
│  │ Subtotal: Rs 500                                     │  │
│  │ Total:    Rs 500                                     │  │
│  │                                                      │  │
│  │ [Cancel]  [Create Invoice]                           │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────┘
                             ↓
┌────────────────────────────────────────────────────────────┐
│         INVOICE CREATED WITH PRICES                         │
│                                                             │
│  Invoice INV-12345678 Created Successfully                 │
│                                                             │
│  BACK IN INVOICES LIST:                                    │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ INV-# │ Patient   │ Total  │ Paid │ Status  │ View  │  │
│  ├──────────────────────────────────────────────────────┤  │
│  │INV-123│ John Doe  │ Rs 500 │ Rs 0 │ Unpaid  │ View  │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  Click "View" → See Itemized Details:                      │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Invoice #: INV-12345678                              │  │
│  │                                                      │  │
│  │ Invoice Items                                        │  │
│  │ • Blood Test (1x) - Rs 500                           │  │
│  │                                                      │  │
│  │ Subtotal: Rs 500                                     │  │
│  │ Discount: -Rs 0                                      │  │
│  │ Total:    Rs 500                                     │  │
│  │ Paid:     Rs 0                                       │  │
│  │ Balance:  Rs 500                                     │  │
│  │                                                      │  │
│  │ [💾 Download] [🖨️ Print]                             │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────┘
```

---

## Side-by-Side Comparison

### BEFORE (without prices)

```
Tests Page:
┌───────────────────────────────────┐
│ Sample│ Test Name │ Status │ Actions
├───────────────────────────────────┤
│SMP-001│ Blood Test│Received│ Edit
│SMP-002│ X-Ray     │Received│ Edit
└───────────────────────────────────┘

No prices! ❌


Create Invoice:
└─ Can't see prices
└─ Manual calculation needed
└─ Easy to make mistakes
```

### AFTER (with prices)

```
Tests Page:
┌──────────────────────────────────────┐
│Sample│ Test Name │Status  │ Price
├──────────────────────────────────────┤
│SMP-001│ Blood Test│Received│ Rs 500 ✓
│SMP-002│ X-Ray     │Received│ Rs 1500 ✓
└──────────────────────────────────────┘

Prices visible! ✅


Create Invoice:
├─ See prices in dropdown
├─ Automatic calculations
├─ No manual entry needed
└─ Professional invoicing
```

---

## Step-by-Step: Create Test with Price

### Step 1: Navigate to Tests
```
┌─────────────────┐
│ Sidebar Menu    │
│                 │
│ 📊 Dashboard    │
│ 👥 Patients     │
│ 🧪 Tests      ← HERE
│ 💰 Invoices     │
│ 📋 Follow-ups   │
└─────────────────┘
```

### Step 2: Click New Test
```
┌──────────────────────────────────────┐
│ Tests & Samples                      │
│                                      │
│ [+ New Test] ← CLICK HERE            │
└──────────────────────────────────────┘
```

### Step 3: Modal Opens
```
┌──────────────────────────────────────┐
│ CREATE NEW TEST                      │
│                                      │
│ Patient: [Select patient ▼]          │
│          ↓ Click to see options      │
│          - John Doe                  │
│          - Sarah Khan                │
│          - Ali Hassan                │
│                                      │
│ [Select first]                       │
└──────────────────────────────────────┘
```

### Step 4: Enter Test Name
```
┌──────────────────────────────────────┐
│ CREATE NEW TEST                      │
│                                      │
│ Patient: John Doe ✓                  │
│                                      │
│ Test Name: [             ]           │
│             ↓ Type here               │
│             Blood Test               │
│                                      │
│ [Continue]                           │
└──────────────────────────────────────┘
```

### Step 5: Enter Price (NEW!)
```
┌──────────────────────────────────────┐
│ CREATE NEW TEST                      │
│                                      │
│ Patient: John Doe ✓                  │
│ Test Name: Blood Test ✓              │
│                                      │
│ Price (Rs): [           ] ← NEW!     │
│              ↓ Type here              │
│              500                     │
│                                      │
│ [Continue]                           │
└──────────────────────────────────────┘
```

### Step 6: Select Status
```
┌──────────────────────────────────────┐
│ CREATE NEW TEST                      │
│                                      │
│ Patient: John Doe ✓                  │
│ Test Name: Blood Test ✓              │
│ Price (Rs): 500 ✓                    │
│                                      │
│ Status: [Received ▼]                 │
│          - Received                  │
│          - In Progress               │
│          - Completed                 │
│                                      │
│ [Create Test]                        │
└──────────────────────────────────────┘
```

### Step 7: Test Created!
```
✓ "Test created successfully with price Rs 500.00"

Test appears in table:
┌──────────────────────────────────────┐
│ SMP-12345 │ Blood Test │ Received │ Rs 500.00
└──────────────────────────────────────┘
```

---

## Using Price in Invoice

### What You See in Dropdown

**BEFORE Selecting Test:**
```
Select test: [▼]
             + Add test
             (empty)
```

**AFTER Clicking Dropdown:**
```
Select test: [▼]
             Blood Test (Rs 500)
             X-Ray (Rs 1500)
             Ultrasound (Rs 2000)
                      ↑
                  Prices shown!
```

### What Happens When You Select

```
SELECT: Blood Test (Rs 500) → [Add]
                    ↓
        Item Added to List:
        ┌─────────────────────────┐
        │ Blood Test  Rs 500  [1] ✕│
        │                         │
        │ Unit Price: AUTO-FILLED!│
        │ Quantity: 1 (default)   │
        │ Line Total: 500         │
        └─────────────────────────┘
                    ↓
        Update Invoice Total:
        Subtotal: Rs 500
        Total:    Rs 500
```

---

## Price Data Flow

```
CREATE TEST
   ↓
Test Saved:
{
  id: "123",
  name: "Blood Test",
  price: 500          ← Stored
  patient: "John"
}
   ↓
Saved to Storage
(browser localStorage)
   ↓
When Creating Invoice:
   ↓
Dropdown loads tests
   ↓
Shows: "Blood Test (Rs 500)"
                        ↑
                  From storage
   ↓
User Selects: Blood Test
   ↓
Price auto-filled: Rs 500
   ↓
Item added:
{
  test_name: "Blood Test",
  unit_price: 500     ← From storage
  quantity: 1
  line_total: 500
}
   ↓
Invoice Created with
complete price data
```

---

## Error Prevention

### Validation Rules

```
Field: Price
Rule: Must be > 0
Error: "Please enter a valid price (must be greater than 0)"

Examples:
✓ Valid:  500, 500.50, 1000, 0.99
✗ Invalid: 0, -100, -50.99, empty
```

### What Happens If...

**Scenario 1: Empty Price**
```
Click [Create Test]
   ↓
Empty price field
   ↓
⚠️ Toast message:
"Please enter a valid price (must be > 0)"
   ↓
Modal stays open
Modal doesn't close
Can fix and retry
```

**Scenario 2: Invalid Price (0)**
```
Price: 0
   ↓
Click [Create Test]
   ↓
⚠️ Toast message:
"Please enter a valid price (must be > 0)"
   ↓
Try again with: 500
✓ Success
```

**Scenario 3: Decimal Price**
```
Price: 500.50
   ↓
[Create Test]
   ↓
✓ Test Created
Shows in table: Rs 500.50
✓ Works perfectly!
```

---

## Invoice Item Calculation Example

### Step-by-Step Calculation

```
USER ACTIONS:
1. Select: Blood Test (Rs 500)
   Add ✓

2. Select: X-Ray (Rs 1500)
   Add ✓

3. Select: Ultrasound (Rs 2000)
   Add ✓

4. Change Ultrasound Qty to 2
   [Qty: 2]


ITEMS LIST:
┌────────────────────────────────────┐
│ Blood Test      Rs 500   Qty: 1    │
│ X-Ray           Rs 1500  Qty: 1    │
│ Ultrasound      Rs 2000  Qty: 2    │
└────────────────────────────────────┘


CALCULATIONS (Auto):
Blood Test:     500 × 1 = 500
X-Ray:          1500 × 1 = 1500
Ultrasound:     2000 × 2 = 4000
                           ─────
Subtotal:                  6000


5. Enter Discount: 500


FINAL TOTAL:
Subtotal:       6000
Discount:      -500
               ─────
Total:         5500
```

---

## Summary Diagram

```
┌─────────────────────────────────────────┐
│         COMPLETE WORKFLOW               │
├─────────────────────────────────────────┤
│                                         │
│  🧪 TEST CREATION                      │
│  ├─ Test Name: "Blood Test"            │
│  ├─ Price: Rs 500 ← NEW                │
│  └─ Stored in app.data.tests           │
│                                         │
│  ⬇️                                     │
│                                         │
│  📊 TEST DISPLAY                       │
│  ├─ Tests Page shows all tests         │
│  ├─ With prices visible ✓              │
│  └─ Stored in localStorage             │
│                                         │
│  ⬇️                                     │
│                                         │
│  💰 INVOICE CREATION                   │
│  ├─ Select test from dropdown          │
│  ├─ Price auto-fills ✓                 │
│  ├─ Set quantity                       │
│  └─ Total calculates ✓                 │
│                                         │
│  ⬇️                                     │
│                                         │
│  📄 INVOICE SAVED                      │
│  ├─ Test name stored                   │
│  ├─ Unit price saved                   │
│  ├─ Quantity recorded                  │
│  └─ Line totals calculated             │
│                                         │
│  ⬇️                                     │
│                                         │
│  🖨️ PRINT/DOWNLOAD                     │
│  ├─ Shows all test prices              │
│  ├─ Professional itemization           │
│  └─ Ready for records                  │
│                                         │
└─────────────────────────────────────────┘
```

This visual guide shows the complete flow from creating a test with a price to using it in an invoice!
