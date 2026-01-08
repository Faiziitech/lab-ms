# LabMS - Laboratory Management System

A modern, fully-functional **Vanilla JavaScript Laboratory Management System** with zero dependencies. Pure HTML, CSS, and JavaScript—no React, Vue, or any frameworks.

## 🚀 Features

### Core Functionality
- **Dashboard**: Real-time overview with statistics and recent activity
- **Patient Management**: Complete CRUD operations for patient records
- **Test Tracking**: Create and manage laboratory tests with sample IDs
- **Invoice System**: Generate invoices, track payments, record transactions
- **Follow-ups**: Schedule and manage patient follow-up appointments
- **Authentication**: Demo login with persistent session storage

### Technical Highlights
✅ **Vanilla JavaScript** - No frameworks, 100% pure JS  
✅ **LocalStorage Persistence** - All data saved locally  
✅ **Responsive Design** - Works on mobile, tablet, and desktop  
✅ **Modal Dialogs** - Modern UI with smooth interactions  
✅ **Real-time Search** - Instant filtering of tables  
✅ **Professional Design** - Complete design system included  
✅ **Toast Notifications** - User feedback on actions  

## 📁 Project Structure

```
/
├── index.html          # Main HTML entry point
├── styles.css          # Complete CSS design system (1000+ lines)
├── js/
│   └── app.js         # Application logic (900+ lines)
└── README.md          # This file
```

**Total Size**: ~50KB of pure code (no dependencies)

## 🎯 Quick Start

### Requirements
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No build process or installation needed

### Running the App

1. Open `index.html` in your browser
2. **Demo Login**: Use any email and password
   - Email: `demo@example.com`
   - Password: `any-password`

That's it! You're ready to use the system.

## 🎨 Design System

### Color Palette
- **Primary**: Teal (#2d9b7d) - Main branding color
- **Success**: Green (#10b981) - Positive actions
- **Warning**: Amber (#f59e0b) - Alerts and warnings
- **Destructive**: Red (#ef4444) - Dangerous actions
- **Info**: Blue (#3b82f6) - Information

### Components
- **Buttons**: Primary, Secondary, Ghost variants
- **Cards**: Stat cards, content cards with hover effects
- **Forms**: Organized form groups with validation
- **Tables**: Data tables with responsive scrolling
- **Modals**: Modal dialogs for forms and confirmations
- **Badges**: Status badges in multiple colors
- **Navigation**: Sidebar with active state indicators

## 📊 Pages & Features

### Dashboard
- Summary statistics (patients, registrations, tests, completions)
- Recent tests list with quick access
- Navigation hub to other sections

### Patients Management
- Add new patients with contact details
- Store age, gender, address information
- Search by name or phone number
- Sortable patient list

### Tests & Samples
- Create tests for registered patients
- Auto-generated sample IDs (SMP-XXXXXXXX)
- Track test status (Received, In Progress, Completed)
- Filter tests by status
- Associate tests with patients

### Invoice Management
- Generate patient invoices
- Apply discounts
- Track payment status (Unpaid, Partial, Paid)
- Record payments with methods (Cash, Card, Online)
- View payment details and balance due

### Follow-up Scheduling
- Schedule future follow-ups with patients
- Add notes to follow-ups
- Mark follow-ups as complete
- Filter by pending/completed status
- Date-based tracking

## 💾 Data Storage

All data is stored in **localStorage** with these keys:
- `labms_user` - Current logged-in user
- `labms_patients` - Patient records
- `labms_tests` - Test records
- `labms_invoices` - Invoice records
- `labms_followups` - Follow-up records

Data persists across browser sessions. Clear browser storage to reset the app.

## 🏗️ Code Architecture

### Main Modules

**State Management** (`app` object)
```javascript
{
  currentUser: null,
  currentRole: null,
  isAuthenticated: false,
  data: { patients: [], tests: [], invoices: [], followups: [] }
}
```

**Storage Module** (localStorage wrapper)
```javascript
storage.setUser()    // Save user session
storage.getUser()    // Get current user
storage.setData()    // Save records
storage.getData()    // Load records
```

**UI Module** (DOM manipulation)
```javascript
ui.setContent()      // Render page HTML
ui.showModal()       // Display modal dialog
ui.hideModal()       // Close modal
ui.showToast()       // Show notification
```

### Page Functions
- `showDashboard()` - Render dashboard page
- `showPatientsPage()` - Patient management
- `showTestsPage()` - Test tracking
- `showInvoicesPage()` - Invoice management
- `showFollowupsPage()` - Follow-up scheduling
- `showAuthPage()` - Login screen

### Data Functions
- `savePatient()` - Add new patient
- `saveTest()` - Create test record
- `saveInvoice()` - Generate invoice
- `saveFollowup()` - Schedule follow-up
- `recordPayment()` - Record invoice payment

## 🔧 Customization Guide

### Adding a New Page

1. Create a render function:
```javascript
function showNewPage() {
  app.currentPage = 'newpage';
  const html = `...your HTML...`;
  ui.setContent(html);
}
```

2. Add sidebar link in `renderSidebar()`:
```javascript
<a href="#" onclick="showNewPage(); return false;" class="sidebar-item">
  📌 New Page
</a>
```

### Changing Colors

Edit CSS variables in `styles.css`:
```css
:root {
  --primary: #2d9b7d;      /* Change this */
  --success: #10b981;
  --warning: #f59e0b;
  /* ... etc */
}
```

### Adding Form Fields

Example - Add email to patient form:
```javascript
<div class="form-group">
  <label class="form-label">Email</label>
  <input type="email" class="input-field" id="patientEmail" placeholder="patient@example.com">
</div>
```

Then update save function:
```javascript
const patient = {
  // ... existing fields
  email: document.getElementById('patientEmail').value,
};
```

## 📱 Responsive Design

The application is fully responsive:
- **Desktop**: Full sidebar navigation (250px), grid layouts
- **Tablet**: Adjusted spacing, 2-column grids
- **Mobile**: Stacked layout, full-width elements

Media breakpoints:
- `@media (max-width: 768px)` - Tablet adjustments
- `@media (max-width: 1024px)` - Small desktop adjustments

## 🎓 Learning Resources

This project demonstrates:
- Vanilla JavaScript patterns (no frameworks)
- DOM manipulation and event handling
- LocalStorage API for persistence
- Form handling and validation
- Responsive CSS design
- Component-based architecture
- State management without Redux
- Modal and notification systems

## 📈 Sample Data

Pre-loaded demo data includes:

**Patients**
- Ahmed Ali (45, Male)
- Fatima Khan (32, Female)
- Hassan Khan (28, Male)

**Tests**
- Complete Blood Count (Completed)
- Blood Glucose (In Progress)

## ⚠️ Limitations

- **Local only**: No server/backend integration
- **Single user**: No multi-user or roles system
- **No reports**: Limited analytics/reporting
- **Browser storage**: Data lost if cache cleared
- **No file upload**: Can't attach documents
- **No real notifications**: No SMS/Email integration

## 🚀 Possible Enhancements

- Backend API integration (Node.js/Express)
- Database persistence (MongoDB/PostgreSQL)
- User authentication system
- Role-based access control
- Advanced reporting & analytics
- SMS/WhatsApp notifications
- Barcode/QR code scanning
- Document upload system
- Payment gateway integration
- Appointment scheduling
- Test result templates
- Multi-lab support

## 🐛 Troubleshooting

**App not loading?**
- Clear browser cache
- Check console for errors (F12)
- Ensure JavaScript is enabled

**Data lost?**
- Data is in localStorage
- Check if cookies/storage is enabled
- Don't clear browser data

**Styling issues?**
- Ensure `styles.css` is in same directory
- Check CSS file size (~40KB)
- Try different browser

## 📄 License

This project is provided as-is for educational and demonstration purposes.

## 👨‍💻 Author Notes

Built to demonstrate that modern, functional web applications don't require heavy frameworks. This system includes:
- Complete feature parity with React-based systems
- Professional UI/UX design
- Production-ready code structure
- Easy to understand and modify
- Zero external dependencies
- Instant loading and fast performance

Perfect for learning web development fundamentals!

---

**Built with**: HTML5 • CSS3 • Vanilla JavaScript  
**No frameworks • No dependencies • Pure web technologies**
