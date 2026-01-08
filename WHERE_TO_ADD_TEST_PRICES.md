# Where to Add Tests with Prices - Visual Location Guide

## Navigation Path

```
┌─────────────────────────────────────┐
│         APP SIDEBAR                 │
│                                     │
│  📊 Dashboard                       │
│  👥 Patients                        │
│  🧪 Tests ← CLICK HERE              │
│  💰 Invoices                        │
│  📋 Follow-ups                      │
│                                     │
│  [Logout]                           │
└─────────────────────────────────────┘
```

---

## Tests Page Layout

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  🧪 Tests & Samples                                    │
│  Track samples and test progress                       │
│                                      [+ New Test] ◄──── CLICK
│                                                         │
│  Search: [search box]  Status: [Filter dropdown]       │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Sample ID │ Test Name  │ Status  │ Price  │ ... │   │
│  ├─────────────────────────────────────────────────┤   │
│  │ SMP-001   │ Blood Test │Received │ Rs 500 │ ... │   │
│  │ SMP-002   │ X-Ray      │Received │ Rs 1500│ ... │   │
│  │ SMP-003   │ Ultrasound │Received │ Rs 2000│ ... │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Click "+ New Test" Button

```
BEFORE CLICK:
┌──────────────────────────────────┐
│ Tests & Samples                  │
│                                  │
│ [+ New Test]                     │
└──────────────────────────────────┘

                ↓ (CLICK)

AFTER CLICK (Modal Opens):
┌──────────────────────────────────────┐
│ CREATE NEW TEST                      │
│                                      │
│ Patient: [Select patient ▼]          │
│          John Doe                    │
│          Sarah Khan                  │
│          Ali Hassan                  │
│                                      │
│ Test Name: [________________]        │
│            Blood Test               │
│                                      │
│ Price (Rs): [________________] ◄─── NEW FIELD!
│             500                      │
│                                      │
│ Status: [Received ▼]                 │
│         Received                     │
│         In Progress                  │
│         Completed                    │
│                                      │
│ [Cancel]  [Create Test]              │
└──────────────────────────────────────┘
```

---

## The Price Field (NEW!)

### Location in Modal
```
┌──────────────────────────────────────┐
│ CREATE NEW TEST                      │
│                                      │
│ Patient: [Select patient ▼]          │
│                                      │
│ Test Name: [________________]        │
│                                      │
│ Price (Rs): [________________] ◄─────┤
│             ^                        │
│             └─── Type price here     │
│                                      │
│ Status: [Received ▼]                 │
│                                      │
│ [Cancel]  [Create Test]              │
└──────────────────────────────────────┘
```

### Field Details
```
Field Name: Price (Rs)
Type: Number input
Placeholder: "e.g., 500"
Required: Yes (must fill)
Valid Range: > 0
Decimals: Allowed
Examples:
  ✓ 500
  ✓ 500.50
  ✓ 1000
  ✗ 0 (must be > 0)
  ✗ -500 (can't be negative)
  ✗ (empty - required)
```

---

## Complete Test Creation Form

### All Fields in Order
```
┌────────────────────────────────────────────────────────┐
│ CREATE NEW TEST                                        │
├────────────────────────────────────────────────────────┤
│                                                        │
│ ①  Patient (required)                                  │
│    [Select patient ▼]                                  │
│    Dropdown shows all patients                         │
│    Choice: John Doe, Sarah Khan, Ali Hassan, etc      │
│                                                        │
│ ②  Test Name (required)                               │
│    [________________]                                  │
│    Type: Blood Test, X-Ray, Ultrasound, etc           │
│                                                        │
│ ③  Price (Rs) (required) ◄─── NEW!                   │
│    [________________]                                  │
│    Type: 500, 1500, 2000, etc                         │
│                                                        │
│ ④  Status (optional)                                  │
│    [Received ▼]                                        │
│    Options: Received, In Progress, Completed          │
│                                                        │
├────────────────────────────────────────────────────────┤
│ [Cancel]  [Create Test]                               │
└────────────────────────────────────────────────────────┘
```

---

## After Creating Test

### Success Message
```
✓ "Test created successfully with price Rs 500.00"
                                            ↑
                                     Shows your price!

Modal closes automatically
```

### Test Appears in Table
```
Tests & Samples Page:

┌─────────────────────────────────────────────────────┐
│ Sample│ Test Name    │ Status  │ Price     │Actions │
├─────────────────────────────────────────────────────┤
│SMP-456│ Blood Test   │Received │ Rs 500.00 │ Edit  │ ◄── NEW
│SMP-457│ X-Ray        │Received │ Rs 1500.00│ Edit  │
│SMP-458│ Ultrasound   │Received │ Rs 2000.00│ Edit  │
└─────────────────────────────────────────────────────┘
                       Price column now showing! ✅
```

---

## Using Price in Invoices

### Invoices Page
```
┌─────────────────────────────────────┐
│ 💰 Invoices                         │
│                                     │
│ [+ Create Invoice] ◄─── CLICK       │
└─────────────────────────────────────┘
```

### Create Invoice Modal
```
┌──────────────────────────────────────┐
│ CREATE INVOICE                       │
│                                      │
│ Patient: [Select patient ▼]          │
│          John Doe                    │
│                                      │
│ INVOICE ITEMS:                       │
│ [Select test ▼]          [Add]       │
│                                      │
│ When clicking dropdown:              │
│ └─ Blood Test (Rs 500) ◄─ Prices!   │
│ └─ X-Ray (Rs 1500)                   │
│ └─ Ultrasound (Rs 2000)              │
│                                      │
│ Select: Blood Test                   │
│ [Add]                                │
│                                      │
│ Items List:                          │
│ Blood Test  Rs 500  [Qty: 1] ✕       │
│ ^^^^^^^^^^ ^^^^^^^                  │
│ From test  Auto-filled! ✅           │
│                                      │
│ Subtotal: Rs 500                     │
│ Total:    Rs 500                     │
│                                      │
│ [Cancel]  [Create Invoice]           │
└──────────────────────────────────────┘
```

---

## Complete User Journey

### Step 1: Navigate to Tests
```
Sidebar Menu
    ↓
Click: 🧪 Tests
    ↓
Tests & Samples Page opens
```

### Step 2: Create Test
```
Click: [+ New Test]
    ↓
Modal opens
    ↓
Fill in:
├─ Patient: John Doe
├─ Test Name: Blood Test
├─ Price: 500 ◄── NEW!
└─ Status: Received
    ↓
Click: [Create Test]
    ↓
✓ Success message
```

### Step 3: See Price in Table
```
Tests page shows:
┌──────────────────────┐
│ Test Name │ Price    │
├──────────────────────┤
│Blood Test │ Rs 500   │ ◄── Price visible!
└──────────────────────┘
```

### Step 4: Use in Invoice
```
Click: 💰 Invoices
    ↓
Click: [+ Create Invoice]
    ↓
Select Patient: John Doe
    ↓
Select Test: [Blood Test (Rs 500)] ◄── Price shows!
    ↓
[Add]
    ↓
Price auto-fills: Rs 500 ✅
    ↓
[Create Invoice]
    ↓
✓ Done!
```

---

## The Price Field - Detailed View

### How It Looks
```
Price (Rs): [____________]
            e.g., 500

Label: "Price (Rs)"
Input type: number
Placeholder text: "e.g., 500"
You type here: 500, 1500, 2000, etc
```

### Validation Happening
```
User enters: 500
System checks: 
├─ Is it empty? No ✓
├─ Is it > 0? Yes ✓
├─ Is it valid? Yes ✓
└─ Accept ✓

User enters: 0
System checks:
├─ Is it empty? No
├─ Is it > 0? No ✗
└─ Show error: "Must be > 0"

User enters: (empty)
System checks:
├─ Is it empty? Yes ✗
└─ Show error: "Please enter a valid price"
```

---

## Visual Checklist

### ✅ Tests Page Components
```
[✓] Sidebar with Tests link
[✓] Tests & Samples page title
[✓] Search field
[✓] Status filter
[✓] [+ New Test] button
[✓] Tests table with columns:
    [✓] Sample ID
    [✓] Test Name
    [✓] Status
    [✓] Price ◄── NEW COLUMN!
    [✓] Actions
```

### ✅ Create Test Modal Components
```
[✓] Modal title: "CREATE NEW TEST"
[✓] Patient dropdown (required)
[✓] Test Name input (required)
[✓] Price input (required) ◄── NEW!
[✓] Status dropdown (optional)
[✓] Cancel button
[✓] Create Test button
```

### ✅ Price Field Attributes
```
[✓] Label: "Price (Rs)"
[✓] Type: number input
[✓] Placeholder: "e.g., 500"
[✓] Required: Yes
[✓] Min value: > 0
[✓] Step: 0.01 (allows decimals)
[✓] Validation: Server-side + client-side
```

---

## Common Questions with Visual Answers

**Q: Where do I see the price field?**
A:
```
Tests → [+ New Test] → Modal → Between "Test Name" and "Status"
                               └─ Price (Rs): [____]
```

**Q: Where does the price show after creating?**
A:
```
Tests table → Price column → Shows: "Rs 500.00"
                             ↑
                        Right side of table
```

**Q: Where do prices appear in invoices?**
A:
```
Invoice creation → Dropdown shows: "Blood Test (Rs 500)"
                                           ↑
                                       Shows price!
```

---

## Summary - Three Key Locations

### Location 1: CREATE TEST
```
Tests Page → [+ New Test] Button
              ↓
              Modal Opens
              ↓
              Price (Rs) Field ◄── ENTER HERE
```

### Location 2: VIEW PRICES
```
Tests Page → Table
             ↓
             Price Column ◄── SHOWS HERE
             Rs 500, Rs 1500, Rs 2000
```

### Location 3: USE IN INVOICE
```
Create Invoice → Test Dropdown
                 ↓
                 Shows: "Blood Test (Rs 500)" ◄── APPEARS HERE
```

---

**Ready to add tests with prices?**

1. Click: 🧪 Tests in sidebar
2. Click: [+ New Test]
3. Fill: Patient, Test Name, Price, Status
4. Click: [Create Test]
5. Done! ✓

Your prices are now ready to use in invoices!
