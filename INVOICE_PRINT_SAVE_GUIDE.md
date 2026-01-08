# Invoice Print & Save Feature Guide

## Overview
The Laboratory Management System now includes full invoice printing and downloading capabilities, allowing users to:
- **Print invoices** - Opens print dialog for direct printing or saving as PDF
- **Download invoices** - Saves invoice as a formatted text file

## Features Added

### 1. Print Invoice Functionality
**Function:** `printInvoice(invoiceId)`

When you click the **🖨️ Print** button on an invoice:
- Opens a new browser window with a professionally formatted invoice
- Displays invoice header with LabMS branding
- Shows patient information and invoice details
- Includes summary table with totals, paid amount, and balance due
- Opens browser's print dialog for:
  - Direct printing to printer
  - Saving as PDF
  - Saving as HTML file

**Print Features:**
- Teal color scheme matching LabMS branding (#2d9b7d)
- Professional invoice layout with clear sections
- Status badge (paid/partial/unpaid) with color coding
- Generated timestamp for audit trail
- Print-optimized styling
- Responsive layout that works on all page sizes

### 2. Download Invoice Functionality
**Function:** `downloadInvoice(invoiceId)`

When you click the **💾 Download** button on an invoice:
- Downloads invoice as a text file (.txt format)
- Formatted with clear sections and borders
- Includes all invoice details
- File named: `INV-XXXXX.txt` (where XXXXX is the invoice number)
- Easily readable and shareable format

**Download Format:**
```
====================================
LABORATORY MANAGEMENT SYSTEM (LabMS)
INVOICE RECEIPT
====================================

INVOICE NUMBER: INV-001
DATE: [Invoice Date]
GENERATED: [Current Date/Time]

[Patient Information]
[Invoice Summary]
[Status]
[Terms & Conditions]
```

### 3. Invoice Details Modal Enhancement

The invoice details modal now includes two new action buttons:

**Before:** Only showed invoice details with "Record Payment" button

**After:** Includes:
- 💾 **Download** button - Saves invoice as text file
- 🖨️ **Print** button - Opens formatted invoice for printing
- Original "Record Payment" button (if balance remaining)

Buttons are displayed as:
- Small, full-width buttons in invoice details view
- Easy to tap/click on mobile and desktop
- Located between balance information and modal footer buttons

## How to Use

### Printing an Invoice

1. Navigate to **Invoices** page
2. Click **View** on any invoice
3. Click **🖨️ Print** button in the invoice details modal
4. Browser print dialog opens showing formatted invoice
5. Choose:
   - **Print to Printer** - to print immediately
   - **Save as PDF** - to save as PDF file
   - **Cancel** - to close dialog

### Downloading an Invoice

1. Navigate to **Invoices** page
2. Click **View** on any invoice
3. Click **💾 Download** button in the invoice details modal
4. File automatically downloads as `INV-XXXXX.txt`
5. Open in text editor or any application
6. Share or save for records

## Invoice Information Included

### Print View Includes:
- Invoice number and date
- LabMS header with professional branding
- Patient name
- Invoice amount breakdown:
  - Total invoice amount
  - Amount paid (in green)
  - Balance due (in red)
- Current status (Paid/Partial/Unpaid)
- Generated timestamp
- Professional footer with disclaimer

### Download File Includes:
- Complete invoice details in text format
- Easy-to-read structure with section headers
- All financial information
- Status information
- Terms and conditions
- Suitable for email, storage, or printing

## Technical Details

### New Functions Added to js/app.js:

1. **`printInvoice(invoiceId)`** (Line 815)
   - Retrieves invoice data
   - Generates formatted HTML
   - Opens new browser window
   - Triggers print dialog

2. **`downloadInvoice(invoiceId)`** (Line 836)
   - Retrieves invoice data
   - Generates formatted text content
   - Creates downloadable file
   - Shows success notification

3. **`generateInvoiceHTML(invoice, balance)`** (Line 857)
   - Creates professional HTML invoice layout
   - Includes embedded CSS for styling
   - Supports print media queries
   - Returns complete HTML document

4. **`generateInvoiceCSV(invoice, balance)`** (Line 957)
   - Formats invoice data as readable text
   - Includes all relevant information
   - Proper section formatting
   - Returns trimmed text content

### Modified Functions:

**`showInvoiceDetails(invoiceId)`** (Line 713)
- Added print and download buttons to invoice modal
- Buttons styled as small, full-width action buttons
- Buttons appear above modal footer buttons
- Uses emoji icons for clear visual identification

## Browser Compatibility

✅ **Supported Browsers:**
- Chrome/Edge (Windows)
- Firefox
- Safari
- Chrome/Firefox (Mobile)

✅ **Features:**
- Print functionality - Works on all browsers
- Download functionality - Works on all browsers
- PDF generation - Available through browser print dialog
- Local storage - Persistent invoice history

## File Format Notes

### Print View (.html)
- When "Save as PDF" is used, creates clean PDF
- When printed, maintains all formatting
- Professional appearance suitable for records
- Can be printed directly from browser or saved

### Downloaded Text File (.txt)
- Plain text format for universal compatibility
- Opens in any text editor (Notepad, Word, etc.)
- Email-friendly format
- Easy to parse or import into other systems

## Storage and Records

Both printed and downloaded invoices:
- Include generated timestamp for audit trail
- Reference unique invoice number
- Show patient and financial details
- Can be stored for compliance and records
- Do not modify the original invoice data in LabMS

## Troubleshooting

**Print dialog doesn't open:**
- Check browser pop-up settings
- Try using Ctrl+P (Cmd+P on Mac) directly
- Ensure JavaScript is enabled

**Download button doesn't work:**
- Check browser download settings
- Try downloading to a different location
- Ensure file system has write permissions

**Formatting looks wrong in print:**
- Check printer settings
- Try different margin/paper size settings
- Test with "Save as PDF" option
- Adjust zoom level in print preview

## Future Enhancements

Possible future additions:
- Email invoice directly
- PDF generation with custom branding
- Batch printing multiple invoices
- Invoice templates customization
- Digital signature support
- Recurring invoice printing
