# Unity Capital - Capital Management System

## 📋 Project Overview
Unity Capital is a Real-Time Capital Management System (RCMS) built as a Progressive Web App (PWA) using Firebase backend.

## 🚀 Complete File List (12 Files)

| # | File | Description | Size |
|---|------|-------------|------|
| 1 | `index.html` | Splash → Google Login → PIN → Dashboard | 34 KB |
| 2 | `members.html` | Member list, search, add new member | 16 KB |
| 3 | `deposits.html` | Monthly/One-time deposits + auto penalty | 22 KB |
| 4 | `sales.html` | Installment sales, collection tracking | 22 KB |
| 5 | `investments.html` | Investment CRUD, profit/loss distribution | 24 KB |
| 6 | `withdrawals.html` | Member withdrawal processing | 16 KB |
| 7 | `expenses.html` | Expense tracking by category | 14 KB |
| 8 | `cashbook.html` | Real-time cash book with filters | 10 KB |
| 9 | `reports.html` | Reports hub (PDF export coming soon) | 6 KB |
| 10 | `settings.html` | User profile, admin panel, sign out | 9 KB |
| 11 | `manifest.json` | PWA manifest for installable app | 425 B |
| 12 | `sw.js` | Service Worker for offline caching | 716 B |

**Total: 174 KB | 12 Files**

---

## 🔥 Firebase Setup Steps

### 1. Enable Authentication
- Firebase Console → Authentication → Sign-in method
- Enable **Google** provider
- Add authorized domain: `localhost` (for testing)

### 2. Enable Realtime Database
- Firebase Console → Build → Realtime Database
- Create database in **asia-southeast1**
- Start in **test mode** (for development)

### 3. Add Initial Data
Go to Database → + Add data:
```json
{
  "settings": {
    "orgName": "Unity Capital",
    "startDate": "2026-06-01",
    "fiscalYearStart": "06-01",
    "currentYear": "2026-2027",
    "currency": "৳",
    "viewerPIN": "1234",
    "editorPIN": "9966",
    "roles": {
      "admin": ["unitycapital2026@gmail.com"],
      "editor": ["mdmujammelhoqueladen@gmail.com"],
      "viewer": [],
      "pending": []
    }
  },
  "cashBook": {
    "currentBalance": 0,
    "entries": {}
  }
}
```

### 4. Database Rules
```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```
> ⚠️ For production, use stricter rules (see blueprint Part 12)

---

## 📱 How to Deploy

### Option 1: Firebase Hosting (Recommended)
```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login
firebase login

# Initialize (run in project folder)
firebase init hosting
# Select: unity-capital-v3
# Public directory: . (current folder)
# Configure as SPA: No

# Deploy
firebase deploy
# URL: https://unity-capital-v3.web.app
```

### Option 2: GitHub Pages
```bash
# 1. Create repo on github.com
# 2. Upload all 12 files
# 3. Settings → Pages → Source: Deploy from branch → main
# URL: https://yourusername.github.io/unity-capital
```

### Option 3: Netlify (Easiest)
- Go to [netlify.com](https://netlify.com)
- Drag & drop your project folder
- Instant live URL!

---

## 🔑 User Roles & Login

| Role | Gmail | PIN | What They Can Do |
|------|-------|-----|------------------|
| **Admin** | unitycapital2026@gmail.com | 9966 | Everything + Settings |
| **Editor** | mdmujammelhoqueladen@gmail.com | 9966 | Add/Edit/Delete data |
| **Viewer** | Approved emails | 1234 | View only |

### Login Flow:
1. Open app → Splash screen (2 sec)
2. Google Sign-In
3. Firebase checks if email is registered
4. If registered → PIN screen → Dashboard
5. If not registered → "Awaiting Approval" screen

---

## ✅ Features Implemented (Working)

### Authentication & Security
- ✅ Google OAuth 2.0 login
- ✅ PIN-based secondary authentication
- ✅ Role-based access control (Admin/Editor/Viewer)
- ✅ Pending approval system for new users

### Dashboard
- ✅ Real-time Total Assets calculation
- ✅ Cash on Hand + Invested breakdown
- ✅ 6 stat cards (Deposit, Profit, Penalty, Loss, Members, Investments)
- ✅ Alert system (Overdue, Upcoming, Late deposits)
- ✅ Ownership distribution bar chart (top 5 members)
- ✅ Quick action buttons (8 shortcuts)

### Members
- ✅ View all members with search
- ✅ Add new member (auto UCM code)
- ✅ Member stats (Capital, Ownership, Profit)
- ✅ Active/Exited status

### Deposits
- ✅ Monthly deposit tracking
- ✅ Auto penalty calculation (Day 11-20: ৳100, Day 21-31: ৳200)
- ✅ Summary bar (Expected/Collected/Pending)
- ✅ Month navigation
- ✅ Cash book auto-update

### Installment Sales
- ✅ Create new sale with auto calculation
- ✅ Extra % → Selling Price → Installment breakdown
- ✅ Auto-generate payment schedule
- ✅ Progress tracking with visual bar
- ✅ Running/Completed status

### Investments
- ✅ Create investment with partner share
- ✅ Profit/Loss % configuration
- ✅ Close investment with sale amount
- ✅ Auto profit distribution to members by ownership %
- ✅ Cash book integration

### Withdrawals
- ✅ Process member withdrawals
- ✅ Capital balance validation
- ✅ Ownership % auto-recalculation
- ✅ Cash book deduction

### Expenses
- ✅ Category-based expense tracking
- ✅ Monthly summary
- ✅ Cash book integration

### Cash Book
- ✅ Real-time balance display
- ✅ All transaction history
- ✅ Credit/Debit filter
- ✅ Running balance per entry

### Settings
- ✅ User profile display
- ✅ Admin-only panel (hidden for Editor/Viewer)
- ✅ Sign out

### PWA
- ✅ Installable on Android/iOS
- ✅ Offline caching (basic)
- ✅ Theme color, icons, splash

---

## 🔄 Features Coming Soon
- 📄 PDF Report generation
- 📊 Charts & graphs
- 🔔 Push notifications
- 🗑️ Trash/Restore system
- 📦 Year-end closing & archive
- 💾 JSON backup/restore
- 📱 Native APK via TWA

---

## 🎨 Design System

| Token | Color | Usage |
|-------|-------|-------|
| Navy Blue | #1B2E5C | Primary, buttons |
| Gold | #C9A961 | Accent, headings, borders |
| Green | #2E8B57 | Success, profit, positive |
| Dark BG | #0F1729 | App background |
| Card BG | #1A2544 | Cards, panels |
| Danger | #EF4444 | Loss, overdue, errors |
| Warning | #F59E0B | Upcoming, alerts |
| Info | #3B82F6 | General info |

---

## 📝 Currency & Format
- Currency: **৳ BDT (Bangladeshi Taka)**
- Number format: 10,000
- Date format: 25 Dec 2024
- Financial Year: 1 June → 31 May

---

## 🛠️ Tech Stack
| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, Vanilla JS |
| Backend | Firebase (Google) |
| Database | Firebase Realtime Database |
| Auth | Firebase Google Authentication |
| Hosting | Firebase Hosting / GitHub Pages / Netlify |
| PWA | Service Worker, Manifest |

---

## ⚠️ Security Notes
1. **Never commit Firebase API keys to public repos** (use environment variables)
2. **Change PINs regularly**
3. **Use Firebase Security Rules** for production
4. **Enable Firebase App Check** to prevent abuse

---

## 🆘 Support
If you face any issues:
1. Check browser console for errors
2. Verify Firebase project settings match
3. Ensure database rules allow read/write
4. Check that `settings/roles` node exists in database

---

**Unity Capital v1.0**
*Together We Save, Together We Grow*

Prepared: July 2026 | Firebase Project: unity-capital-v3
