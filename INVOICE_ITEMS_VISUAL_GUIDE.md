# Invoice Items - Quick Visual Guide

## Create Invoice Flow

```
┌─────────────────────────────────────────────────────────┐
│              CREATE INVOICE MODAL                        │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  Patient:  [Select patient ▼]                            │
│                                                           │
├─────────────────────────────────────────────────────────┤
│                    INVOICE ITEMS                         │
│                                                           │
│  Test Name          Unit Price   Qty                     │
│  ─────────────────────────────────────                   │
│  Blood Test         Rs 500       [2] ✕                   │
│  X-Ray              Rs 1500      [1] ✕                   │
│  Ultrasound         Rs 2000      [1] ✕                   │
│                                                           │
│  [Select test ▼]                        [Add]            │
│                                                           │
├─────────────────────────────────────────────────────────┤
│  SUMMARY                                                  │
│                                                           │
│  Subtotal:     Rs 5000                                   │
│  Discount:     [500.00]   ← Can edit                     │
│  ─────────────────────────                               │
│  Total:        Rs 4500                                   │
│                                                           │
├─────────────────────────────────────────────────────────┤
│        [Cancel]              [Create Invoice]            │
└─────────────────────────────────────────────────────────┘
```

## Invoice Details - After Creation

```
┌─────────────────────────────────────────────────────────┐
│              INVOICE DETAILS                             │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  Invoice Number: INV-12345678                            │
│                                                           │
│  Invoice Items                                           │
│  ┌───────────────────────────────────────────────────┐   │
│  │ Blood Test (2x) - Rs 1000                         │   │
│  │ X-Ray (1x) - Rs 1500                              │   │
│  │ Ultrasound (1x) - Rs 2000                         │   │
│  └───────────────────────────────────────────────────┘   │
│                                                           │
│  ┌───────────────────────────────────────────────────┐   │
│  │ Subtotal:        Rs 4500                          │   │
│  │ Discount:        -Rs 500                          │   │
│  │ Total:           Rs 4000                          │   │
│  │ Paid:            Rs 0                             │   │
│  │ Balance:         Rs 4000                          │   │
│  └───────────────────────────────────────────────────┘   │
│                                                           │
│  [💾 Download]  [🖨️ Print]                               │
│                                                           │
├─────────────────────────────────────────────────────────┤
│        [Close]                    [Record Payment]       │
└─────────────────────────────────────────────────────────┘
```

## Printed Invoice (Professional Format)

```
╔═════════════════════════════════════════════════════════╗
║                    ⚕️ LabMS                              ║
║        Laboratory Management System                      ║
║          Invoice: INV-12345678                           ║
╚═════════════════════════════════════════════════════════╝

PATIENT INFORMATION
───────────────────
Name: John Doe

INVOICE DETAILS
───────────────
Invoice Date: Jan 8, 2024
Status: Unpaid

INVOICE ITEMS
─────────────
Test Name          Qty    Unit Price    Total
─────────────────────────────────────────────
Blood Test         2      Rs 500        Rs 1000
X-Ray              1      Rs 1500       Rs 1500
Ultrasound         1      Rs 2000       Rs 2000

SUMMARY
───────
Subtotal:          Rs 4500
Discount:          -Rs 500
Invoice Amount:    Rs 4000
Amount Paid:       Rs 0
Balance Due:       Rs 4000

───────────────────────────────────────────────
Generated: Jan 8, 2024 10:30 AM
```

## Downloaded File Format

```
====================================
LABORATORY MANAGEMENT SYSTEM (LabMS)
INVOICE RECEIPT
====================================

INVOICE NUMBER: INV-12345678
DATE: Jan 8, 2024
GENERATED: Jan 8, 2024 10:30 AM

------------------------------------
PATIENT INFORMATION
------------------------------------
Name: John Doe

------------------------------------
INVOICE ITEMS
------------------------------------
Blood Test
  Qty: 2 x Rs 500.00 = Rs 1000.00

X-Ray
  Qty: 1 x Rs 1500.00 = Rs 1500.00

Ultrasound
  Qty: 1 x Rs 2000.00 = Rs 2000.00

------------------------------------
INVOICE SUMMARY
------------------------------------
Subtotal:       Rs 4500.00
Discount:       -Rs 500.00
Invoice Amount: Rs 4000.00
Amount Paid:    Rs 0.00
Balance Due:    Rs 4000.00

Status: UNPAID

------------------------------------
TERMS & CONDITIONS
------------------------------------
This invoice is valid for payment.
Please contact the laboratory for any queries.

====================================
Thank you for your business!
====================================
```

## How Item Quantity Works

```
Initial Invoice Item:
┌──────────────────────────────────────┐
│ Blood Test        Rs 500        [1] ✕│  ← Quantity = 1
└──────────────────────────────────────┘    Line Total = 500

User Changes Quantity:
┌──────────────────────────────────────┐
│ Blood Test        Rs 500        [2] ✕│  ← Quantity = 2
└──────────────────────────────────────┘    Line Total = 1000

Calculation: Unit Price (500) × Quantity (2) = Line Total (1000)
```

## Total Calculation Example

```
Step 1: Add Items
─────────────────
Test 1: Blood Test       Qty: 2  Unit Price: 500    Line Total: 1000
Test 2: X-Ray            Qty: 1  Unit Price: 1500   Line Total: 1500
Test 3: Ultrasound       Qty: 1  Unit Price: 2000   Line Total: 2000

Step 2: Calculate Subtotal
──────────────────────────
SUBTOTAL = 1000 + 1500 + 2000 = Rs 4500

Step 3: Apply Discount
──────────────────────
Discount: Rs 500

Step 4: Calculate Total
───────────────────────
TOTAL = SUBTOTAL - DISCOUNT
TOTAL = 4500 - 500 = Rs 4000
```

## Add Item Button Click Flow

```
┌──────────────────────────────────────────────────────┐
│  [Select test ▼]              [Add]                  │
└──────────────────────────────────────────────────────┘
              │                    │
              │                    └──→ Click
              │
              └──→ Select: Blood Test
                     ID: t1
                     Price: 500

                          ↓

        ┌─────────────────────────────────┐
        │ Add Item Function               │
        │                                 │
        │ Get test from test catalog      │
        │ Unit Price: Rs 500 (auto)       │
        │ Quantity: 1 (default)           │
        │ Create item object              │
        └─────────────────────────────────┘
                          ↓

        ┌─────────────────────────────────┐
        │ Render Items List                │
        │                                 │
        │ Blood Test  Rs 500  [1] ✕        │
        └─────────────────────────────────┘
                          ↓

        ┌─────────────────────────────────┐
        │ Update Invoice Total             │
        │                                 │
        │ Subtotal: Rs 500                │
        │ Total:    Rs 500                │
        └─────────────────────────────────┘

        Reset dropdown to "Select test"
        Ready for next item
```

## User Actions & Results

```
╔════════════════════════════════════════════════════════╗
║              INVOICE ITEM OPERATIONS                   ║
╠════════════════════════════════════════════════════════╣
║                                                        ║
║  ACTION              RESULT                            ║
║  ─────────────────────────────────────────────────    ║
║  Add Item            Item appears in list with:        ║
║                      • Test name from catalog           ║
║                      • Unit price from catalog          ║
║                      • Default quantity: 1             ║
║                                                        ║
║  Change Qty [2]      • Item updates instantly           ║
║                      • Line total recalculates          ║
║                      • Invoice total updates            ║
║                                                        ║
║  Click ✕             • Item removed from list           ║
║                      • Invoice total updates            ║
║                      • No confirmation needed           ║
║                                                        ║
║  Enter Discount      • Discount applied                 ║
║  [500]               • Final total updates              ║
║                                                        ║
║  Click Create        • Invoice saved with items         ║
║  Invoice            • Returns to invoices page          ║
║                      • Shows success message            ║
║                                                        ║
╚════════════════════════════════════════════════════════╝
```

## Comparison: Old vs New Invoice System

```
┌──────────────────────────────────────────────────────┐
│                    OLD SYSTEM                         │
├──────────────────────────────────────────────────────┤
│ Patient:      [Select]                               │
│ Amount:       [Enter number]                         │
│ Discount:     [Enter number]                         │
│                                                      │
│ Total = Amount - Discount                            │
└──────────────────────────────────────────────────────┘

                         ↓↓↓ UPGRADED TO ↓↓↓

┌──────────────────────────────────────────────────────┐
│                    NEW SYSTEM                         │
├──────────────────────────────────────────────────────┤
│ Patient:      [Select]                               │
│                                                      │
│ Invoice Items:                                       │
│  • Select tests from catalog                         │
│  • Adjust quantities (1-10)                          │
│  • Remove unwanted items                             │
│  • Prices auto-pulled from catalog                   │
│                                                      │
│ Summary:                                             │
│  Subtotal = Sum of (Price × Qty)                    │
│  Discount = [Enter number]                           │
│  Total = Subtotal - Discount                         │
│                                                      │
│ Invoices show:                                       │
│  ✓ Each test with quantity and price                │
│  ✓ Line totals for each item                         │
│  ✓ Professional itemized documents                   │
│  ✓ Complete financial breakdown                      │
└──────────────────────────────────────────────────────┘
```

## Real-World Example

### Scenario: Creating Invoice for Patient

```
STEP 1: Open Create Invoice Dialog
        ↓
STEP 2: Select Patient "Ahmed Ali"
        ↓
STEP 3: Add Items
        • Select "CBC Test" (Rs 800) → Add
        • Select "Thyroid Test" (Rs 1200) → Add
        • Select "Lipid Profile" (Rs 950) → Add
        ↓
STEP 4: Adjust Quantities
        • CBC Test: Change to 1 (already 1)
        • Thyroid Test: Change to 1 (already 1)
        • Lipid Profile: Change to 2 (was 1)
        ↓
STEP 5: Apply Discount
        • Enter: 200 (package discount)
        ↓
STEP 6: Review Totals
        • Subtotal: Rs 3950 (800 + 1200 + 950×2)
        • Discount: Rs 200
        • Total:    Rs 3750
        ↓
STEP 7: Click "Create Invoice"
        ↓
RESULT: Invoice INV-12345678 Created
        • Saved with all items
        • Can be printed
        • Can be downloaded
        • Payment can be recorded
```

This visual guide shows how the invoice items system works at every step!
