# Quick Start - Add Test with Price → Use in Invoice

## The Problem Was
When creating invoices, tests didn't have prices defined, so you had to manually calculate everything.

## The Solution
Now tests include prices! When you create a test, you set the price once, and it's automatically used in all invoices.

---

## 3-Step Quick Start

### STEP 1: Create a Test with Price
```
Go to: Tests (sidebar)
Click: + New Test

Fill in:
├─ Patient: (select from dropdown)
├─ Test Name: (e.g., "Blood Test")
├─ Price (Rs): (e.g., "500") ← THIS IS NEW!
└─ Status: (received/in_progress/completed)

Click: Create Test ✓
```

### STEP 2: See Price in Tests Table
```
After creating test, you'll see:

┌────────────────────────────────────────┐
│ SMP-ABC  Blood Test  Received  Rs 500  │
│ SMP-DEF  X-Ray       Received  Rs 1500 │
│ SMP-GHI  Ultrasound  Received  Rs 2000 │
└────────────────────────────────────────┘
         ↑                        ↑
      Sample ID              Price (NEW!)
```

### STEP 3: Use Price in Invoice
```
Go to: Invoices
Click: + Create Invoice

Fill in:
├─ Patient: (select from dropdown)
└─ Invoice Items:
   ├─ Select test dropdown
   │  (Shows: "Blood Test (Rs 500)" ← Prices show!)
   ├─ Click: [Add]
   └─ Item appears with price auto-filled!

Review total and click: Create Invoice ✓
```

---

## What Changed

### Before (WITHOUT Prices)
```
🧪 Tests Page:
Sample ID | Test Name  | Status
─────────────────────────────────
SMP-001   | Blood Test | Received
SMP-002   | X-Ray      | Received

❌ No prices visible
❌ Manual calculations needed
```

### After (WITH Prices)
```
🧪 Tests Page:
Sample ID | Test Name  | Status   | Price
──────────────────────────────────────────
SMP-001   | Blood Test | Received | Rs 500
SMP-002   | X-Ray      | Received | Rs 1500

✅ Prices visible
✅ Auto calculations in invoices
```

---

## Where to Add Test with Price

### Location 1: Tests Page
```
Sidebar:
📊 Dashboard
👥 Patients
🧪 Tests         ← Click Here
💰 Invoices
📋 Follow-ups
```

### Location 2: Tests Page Button
```
┌─────────────────────────────┐
│ Tests & Samples             │
│                             │
│ [+ New Test] ← Click HERE   │
└─────────────────────────────┘
```

### Location 3: Modal Form
```
┌─────────────────────────────┐
│ CREATE NEW TEST             │
│                             │
│ Patient: [Patient ▼]        │
│ Test Name: [Blood Test]     │
│ Price (Rs): [500] ← NEW!    │
│ Status: [Received ▼]        │
│                             │
│ [Cancel] [Create Test]      │
└─────────────────────────────┘
```

---

## Example: Complete Workflow

### Example 1: Create Simple Test
```
STEP 1: Go to Tests
STEP 2: Click + New Test

Modal Opens:
├─ Patient: John Doe
├─ Test Name: Blood Test
├─ Price (Rs): 500
└─ Status: Received

Click [Create Test]

RESULT: ✓ Test created with price Rs 500
        ✓ Shows in Tests table
        ✓ Ready to use in invoices
```

### Example 2: Create Multiple Tests
```
TEST 1:
├─ Patient: John Doe
├─ Name: Blood Test
└─ Price: 500

TEST 2:
├─ Patient: John Doe
├─ Name: X-Ray
└─ Price: 1500

TEST 3:
├─ Patient: John Doe
├─ Name: Ultrasound
└─ Price: 2000

RESULT: ✓ 3 tests created
        ✓ All with prices
        ✓ Can now use in invoices
```

### Example 3: Create Invoice with Tests
```
Tests Already Created:
├─ Blood Test @ Rs 500
├─ X-Ray @ Rs 1500
└─ Ultrasound @ Rs 2000

STEP 1: Create Invoice
STEP 2: Select patient

STEP 3: Add items
├─ Select: Blood Test (Rs 500)
│  Click [Add]
├─ Select: X-Ray (Rs 1500)
│  Click [Add]
├─ Select: Ultrasound (Rs 2000)
│  Click [Add]

STEP 4: Result
Items shown:
├─ Blood Test - Rs 500 (1x)
├─ X-Ray - Rs 1500 (1x)
└─ Ultrasound - Rs 2000 (1x)

Total: Rs 4000
✓ Done!
```

---

## Price Entry Rules

### Valid Prices ✅
- `500` - Whole number
- `500.50` - With decimals
- `1000.99` - Larger amount with decimals
- `0.99` - Small price
- `50` - Small whole number

### Invalid Prices ❌
- `` (empty) - Must enter price
- `0` - Price must be > 0
- `-500` - Can't be negative
- `abc` - Must be a number

### Error Message
If you try invalid price:
```
⚠️ "Please enter a valid price (must be greater than 0)"

→ Modal stays open
→ Fix the price and retry
```

---

## How It Works Behind the Scenes

### Data Saved
When you create a test, it saves:
```
{
  id: "123456789",
  sample_id: "SMP-12345",
  name: "Blood Test",
  test_name: "Blood Test",
  price: 500,           ← YOUR ENTERED PRICE
  patient_id: "p1",
  status: "received"
}
```

### When Creating Invoice
The system:
```
1. Loads all tests from storage
2. Shows dropdown with test names
3. Displays prices next to names
4. When you select a test:
   ├─ Gets test_name
   ├─ Gets unit_price (the price you set)
   └─ Automatically fills in invoice

5. Calculates:
   Line Total = unit_price × quantity
```

### When Printing/Downloading
The invoice includes:
```
Blood Test
  Qty: 1 x Rs 500 = Rs 500

X-Ray
  Qty: 2 x Rs 1500 = Rs 3000

Total: Rs 3500
```

---

## FAQ

**Q: Is price required?**
A: Yes! Must enter price when creating test.

**Q: Can I have decimals?**
A: Yes! Like 500.50 or 1250.99

**Q: Will old tests still work?**
A: Yes, tests without prices work but won't show in invoice dropdown unless they have prices now.

**Q: Can I change price after creating test?**
A: Not yet. Create new test if price changes.

**Q: What currency?**
A: Pakistani Rupees (Rs)

**Q: Where does the price show?**
A: 
- Tests page (price column)
- Invoice dropdown (next to test name)
- Printed invoice (line items)
- Downloaded invoice (line items)

**Q: What if I forget to set price?**
A: Modal won't close until you enter valid price.

---

## Common Mistakes & Solutions

### Mistake 1: Forgetting Price
```
Fill form:
├─ Patient: ✓ John
├─ Test Name: ✓ Blood Test
├─ Price: ✗ (empty)
└─ Click [Create]

RESULT:
⚠️ Error: "Please enter a valid price"

FIX: Enter price (e.g., 500)
```

### Mistake 2: Price of 0
```
Fill form:
├─ Price: 0 ✗

RESULT:
⚠️ Error: "Must be greater than 0"

FIX: Use actual price (e.g., 500)
```

### Mistake 3: Negative Price
```
Fill form:
├─ Price: -500 ✗

RESULT:
⚠️ Error: "Must be greater than 0"

FIX: Remove minus sign (e.g., 500)
```

---

## Next Steps

1. ✅ Go to Tests page
2. ✅ Click + New Test
3. ✅ Enter test name
4. ✅ Enter price (e.g., 500)
5. ✅ Click Create Test
6. ✅ Go to Invoices
7. ✅ Create Invoice
8. ✅ Select test → Price auto-fills!
9. ✅ Done!

---

## Key Takeaway

### Before
```
You: How much is Blood Test?
System: No idea, you set it manually
Invoice: Rs ????? (calculated by you)
```

### After
```
You: Create test "Blood Test" Rs 500
System: Saved! Rs 500
Invoice: Uses Rs 500 automatically
You: Done! ✓
```

---

**Status: ✅ Test Prices Now Integrated!**

Ready to add tests with prices? Go to Tests page now!
