# Golden Flour and Oil Mill: Design

## 1. Design principles

1. **One job per screen, one obvious button.** The primary action is always large, full-width, at the bottom within thumb reach.
2. **Pictures, numbers and short words over sentences.** Each service has a big icon (wheat sheaf, mustard seed/oil drop) and color accent, always paired with its name. Colour is never the only signal.
3. **Tap, don't type.** Weight uses a custom number pad, payment mode and service are chips/tiles, customers are picked from recents or search, and defaults cover the common case (cash, paid in full, walk-in).
4. **Show the money before saving.** The live amount is the biggest text on the bill screen, so mistakes get caught before they are saved.
5. **Never lose work, never block work.** Offline is a normal state. Saving always succeeds locally and sync status is always visible.
6. **Forgiving and plain.** Destructive actions ask for confirmation in plain words ("Cancel this bill? ₹128 will be returned to the customer's account") with a big safe option. Undo toast for 5 seconds on non-financial deletes.
7. **Consistent place for everything.** Same bottom bar, same header, same save position on every screen.
8. **Built for sun, dust and one hand.** High contrast, large type, no tiny controls, no drag or pinch gestures, and nothing important at the very top of the screen.
9. **Speed is a feature.** A bill takes under 30 seconds and about 10 taps. See the timing budget in section 8.

## 2. Color palette

Light theme only (best for sunlight readability).

| Token | Hex | Use | Contrast on white / bg |
|---|---|---|---|
| `primary` | `#B45309` | Primary buttons, active tab | 5.0:1 (white text on it) |
| `primary-dark` | `#92400E` | Pressed state, headings accent | 7.3:1 |
| `primary-soft` | `#FEF3C7` | Selected tile/chip background | n/a |
| `bg` | `#FFFBF2` | App background (warm, easy on eyes) | n/a |
| `surface` | `#FFFFFF` | Cards, sheets | n/a |
| `text` | `#1F2937` | Body and numbers | 14:1 |
| `text-muted` | `#4B5563` | Secondary text | 7.5:1 |
| `border` | `#D1D5DB` | Dividers, input outlines | n/a |
| `success` | `#15803D` | Paid, present, online | 5.0:1 |
| `warning` | `#A16207` on `#FEF9C3` | Partial, rates not confirmed, pending sync | 5.1:1 |
| `danger` | `#B91C1C` | Dues, cancel, absent, errors | 6.5:1 |
| `info` | `#1D4ED8` | Informational, links | 6.7:1 |
| `flour` | `#CA8A04` (icon accent) | Flour services | decorative + label |
| `oil` | `#4D7C0F` (icon accent) | Oil services | decorative + label |

Status badges always combine **icon + word + color** (✔ Paid, ◐ Part, ⏳ Due, ✖ Cancelled).

## 3. Typography

- Font stack (no web-font download): `"Noto Sans", "Noto Sans Devanagari", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`. Android ships Noto, so Hindi renders correctly at zero byte cost. Server PDFs embed Noto.
- Sizes are in `rem` and scale with the system font size up to 200%.

| Role | Size / line height | Weight |
|---|---|---|
| Amount (bill total) | 40 / 48 px | 700 |
| Weight display | 36 / 44 px | 700 |
| Screen title | 22 / 28 px | 700 |
| Section header | 18 / 24 px | 600 |
| Body | 17 / 24 px (minimum anywhere: 16 px) | 400 |
| Button label | 18 / 24 px | 600 |
| Caption/meta | 14 / 20 px (only for non-essential info) | 400 |

Hindi text uses +2 px line height for matras. Tabular numerals (`font-variant-numeric: tabular-nums`) for all money and weights.

## 4. Spacing and touch-target rules

- Spacing scale: 4, 8, 12, 16, 24, 32 px. Screen side padding 16 px. Card radius 12 px. Layout designed at **360 × 640**, verified at 320 px width.
- Minimum touch target **48 × 48 dp**. Primary buttons **56 dp** tall, full width. Number-pad keys **64 × 64 dp**. At least **8 dp** between adjacent targets.
- Bottom tab bar 64 dp tall with 5 targets at 72 dp wide each, labelled. Primary actions live in the bottom 40% of the screen (thumb zone). The destructive action is never directly next to the primary one.
- Pressed state is immediate (no 300 ms delay) with a 10 ms vibration on number-pad keys. No hover-only or long-press-only features.
- Inputs: a visible label above each field (not placeholder-only), 56 dp tall, correct `inputmode` (`decimal` for weight, `tel` for phone), `autocomplete` off for names.

## 5. Component library

Built in-house with Tailwind, with no UI-kit dependency, to keep the bundle small.

| Group | Components |
|---|---|
| Actions | `Button` (primary/secondary/danger/ghost, 56 dp), `IconButton`, `Fab`, `Chip` (single/multi select), `SegmentedControl`, `Toggle` |
| Input | `NumberPad` (weight and amount, with ./⌫/clear), `WeightInput`, `PinPad`, `TextField`, `PhoneField`, `SearchBar`, `DatePill` (prev/next day), `Stepper` |
| Business | `ServiceTile` (icon + name + today's rate), `AmountSummary` (weight × rate = amount, round-off, total), `CustomerPicker` (recents, search, "Walk-in"), `PaymentModeChips`, `PaymentSplit` (paid now / balance to udhaar), `BillRow`, `BillPaper` (preview renderer for 58/80/A5), `LedgerRow`, `AttendanceRow` (Present / Half / Absent big toggles), `WorkLogRow`, `RateRow` |
| Feedback | `StatusBadge`, `Toast` (5 s, errors persist), `OfflineBanner`, `SyncPill`, `Skeleton`, `EmptyState`, `ErrorState`, `ConfirmDialog` (plain-words, big buttons), `BottomSheet` |
| Layout | `AppShell`, `TopBar` (title, language toggle, sync pill), `BottomTabBar`, `ListRow`, `Card`, `Section`, `StatTile` |
| Data | `ReportTable` (turns into stacked cards on narrow screens), `BarList` (CSS horizontal bars, no chart library) |

## 6. Navigation

**Bottom tab bar (5 tabs max), role-aware.** The top bar shows the screen title, the language toggle `हिं | EN`, and the sync pill. Back arrow on every non-tab screen. The Android back button always works.

| Tab | Icon + label | Owner | Manager | Staff |
|---|---|---|---|---|
| 1 | ➕ Bill / नया बिल | ✔ (home) | ✔ (home) | hidden unless allowed |
| 2 | 👥 Customers / ग्राहक | ✔ | ✔ | hidden |
| 3 | 🗓 Attendance / हाज़िरी (segment: Attendance · Work) | ✔ | ✔ | ✔ (home, own) |
| 4 | 📊 Reports / रिपोर्ट | ✔ | ✔ | hidden |
| 5 | ⋯ More / और | Rates, Staff, Leaves, Settings, Audit, Backup, Language, Logout | Rates (view), Staff (view), Leaves, Language, Logout | Leave, Language, Logout |

Today's rates also appear as a strip at the top of New Bill (tap to open the Rates screen). The app opens directly on the role's home tab, and the session persists so staff do not re-login daily.

## 7. Screens (in order)

### 7.1 Login
Top: mill logo and name (Hindi + English). Language toggle top-right, large. Middle: phone number field (numeric), then a 6-dot PIN indicator with the `PinPad` (large 3×4 keys). Bottom: "Login / लॉगिन" button (auto-submits at 6 digits). Show/hide-PIN eye. Errors: "Wrong PIN. 3 tries left" and "Locked for 15 minutes, call the owner". Offline first-time login shows "Connect to internet once to start". The returning user's phone number is remembered.

### 7.2 Today's Rates
Header: date pill and status "Confirmed today" (green) or "Not confirmed today" (amber). A list of services, each a `RateRow`: icon, name, **large current rate ₹/kg**, and an edit button (owner only). Tapping edit opens a bottom sheet with the number pad. Bottom: primary "Confirm / Save rates" button. A "Confirm same as yesterday" one-tap for the owner. Section "Rate history" per service (last 30 changes, date, rate, who). Staff/managers see read-only. Empty state: "No rate set. Ask the owner." Validation: rate must be > 0 and within 0.5× to 2× of the previous rate, else a confirm "Rate changed by more than 50%. Is this right?".

### 7.3 New Bill (home)
One scrolling screen with a sticky bottom bar. Top to bottom:
1. **Rate strip:** today's rates, plus an amber banner if unconfirmed.
2. **Service tiles:** 2 large tiles (Flour / Mustard pressing) plus "Other" (more tiles scroll). One is selected, and the selected tile shows rate/kg.
3. **Weight:** big display "42.5 kg" and the 64 dp `NumberPad` (0-9, ., ⌫). Quick-add chips (+5, +10, +25 kg) for repeated sacks. "+ Add another item" link adds a second line.
4. **Live amount card:** `42.5 kg × ₹3.00 = ₹127.50`, then round-off, then **Total ₹128** in 40 px.
5. **Customer:** segmented "Walk-in | Saved customer". Walk-in: optional name field. Saved: `CustomerPicker` showing 5 recent customers as chips and a search bar (type 2 letters). "+ New customer" opens a mini form (name, phone).
6. **Payment:** chips Cash · UPI · Part · Credit. Default is Cash, paid in full. "Part" reveals the amount-paid pad, and the remainder is shown as "Udhaar ₹X". "Credit" and "Part" are disabled for walk-in with the hint "Select a saved customer for udhaar".
7. **Sticky bottom:** primary **"Save Bill / बिल बनाएँ"** (disabled until service and weight are set).
States: loading skeleton for rates, rates-missing error ("Rate not set, ask owner"), saving spinner (< 300 ms local), offline pill, and a success transition straight to Bill Preview.

### 7.4 Bill Preview
Top: success banner "Bill saved ✔ GFM/2627/000123" (or "Saved offline, P-A3-0007 · will sync"). Middle: the **bill rendered exactly as it will print** (`BillPaper`): logo, business name/address/phone, bill no, date/time, customer, item rows (service, weight kg, rate, amount), subtotal, round-off, total, paid (mode), balance/udhaar, previous balance (for saved customers), footer text, UPI QR (optional). A "Cancelled" diagonal watermark if cancelled, "Revised ×2" tag if edited. Bottom actions: **Share on WhatsApp** (primary, green), **Print**, **New Bill**. Overflow menu (owner/manager): Edit, Cancel bill, View history. WhatsApp sharing uses the Web Share API with the PDF, with fallback to a `wa.me` link carrying a text summary. Edit/cancel open a reason sheet and show an "Online needed" message if offline.

### 7.5 Bills list (from Customers tab top action "Today's bills", and Reports)
Date pill (prev/next), search by bill no/name, filter chips (All · Due · Cancelled). Each row: bill no, customer, total, status badge, time. Tap opens Bill Preview. Empty: "No bills yet today" with a "New Bill" button.

### 7.6 Customers
Search bar (sticky), filter chip "Has dues". Rows: avatar initials, name, village/phone, balance on the right (red "₹1,200 due" or green "₹300 advance"). FAB "+ Add customer". Sorted by recent activity. Empty: "No customers yet. Add your first customer." Pagination loads 20 at a time. Offline: cached list with an "Offline" label.

### 7.7 Customer Detail
Top card: name, phone (tap to call, WhatsApp button), village, large **balance** with label. Primary **"Collect payment / पैसा जमा करें"**. Secondary "New bill for this customer". Tabs/segments: **Bills** (list with status), **Ledger** (running statement: date, description, +/−, balance), **Info** (edit). Collect-payment sheet: amount pad, mode chips, "Pay full due ₹1,200" shortcut chip, then confirm and show "Allocated to 2 bills" result and a WhatsApp receipt. Overflow: edit, deactivate, share statement.

### 7.8 Staff (More → Staff)
List of staff: name, role title, salary basis (Daily ₹400 / Monthly ₹9,000), status dot. FAB "+ Add staff". Staff detail/form: name, phone, role title, salary basis (segmented Daily/Monthly), amount, joined date, optional "Give app login" (creates user with role and temporary PIN), deactivate. Owner only for edits. Empty: "Add your staff to start attendance".

### 7.9 Attendance (tab 3, "Attendance" segment)
- **Staff view (own):** a huge **Check-in** button, which turns into **Check-out** with a running "Working since 9:02" timer. Below: today's status and the mini month calendar with colored dots.
- **Owner/manager view:** date pill. A list of all staff, each row has 3 large toggles **P · ½ · A** (Present, Half, Absent) with the check-in/out time if any. Sticky **"Mark all present"** button, then adjust exceptions. A tab "Month": month picker and a per-staff summary table (Present, Half, Absent, Leave, payable days; for daily-wage staff the amount due). Tap a staff row to see the monthly calendar. "Leave" sub-screen: pending requests with Approve/Reject buttons and a "+ Add leave" form (staff, from, to, type, reason).
States: before the first check-in "Not checked in", and offline shows "Saved, will sync".

### 7.10 Work Log (tab 3, "Work" segment)
Date pill and shift chips (Morning · Evening · Full). The list shows entries grouped by staff: work type, service, quantity kg, note. FAB "+ Add work": choose staff (default self for staff role) → work type tiles (Grinding, Pressing, Cleaning, Loading, Packing, Other) → optional service and kg (number pad) → Save (3 taps). Daily total kg per service at the top. Edit/delete by owner/manager, and staff can edit their own same-day entries.

### 7.11 Reports (tab 4)
Hub with 4 cards: **Daily collection**, **Pending dues**, **Weight processed**, **Staff attendance**. Each report: period selector (Today · Yesterday · This month · Custom), summary tiles on top (e.g. Cash ₹X, UPI ₹Y, Credit given ₹Z, Dues collected ₹W, Bills N), then rows below, with `BarList` for weight by service. Footer buttons **PDF** and **Excel** (Android share sheet to WhatsApp/Drive). Dues report: sorted by amount, each row with a "Remind on WhatsApp" button (prefilled Hindi message). Reports need a connection and show the last cached copy when offline.

### 7.12 Settings (More → Settings, owner)
Sections as list rows leading to simple sheets: **Business details** (names en/hi, address, phone, logo, UPI ID), **Bill format** (paper 58/80/A5, language Hindi/English/Both, footer text, bill prefix) with a live preview, **Language** (default for the app), **Users and roles** (add manager/staff, reset PIN), **Permissions** (toggles: managers may set rates; staff may create bills; managers may edit same-day only), **Backup and export** (last backup time/status, "Download all data (ZIP)"), **Audit log** (filter), **About** (version, "Check for update"). Saving shows a toast, and destructive items need confirmation.

## 8. Timing budget for the 30-second bill

| Step | Taps | Typical time |
|---|---|---|
| Tap service tile | 1 | 1 s |
| Enter weight (e.g. 42.5) | 4 | 4 s |
| Customer: leave Walk-in (0), or tap a recent chip (1), or search 2 letters + pick (3) | 0 to 3 | 0 to 5 s |
| Payment: default Cash full (0), or Part/Credit + amount (3 to 5) | 0 to 5 | 0 to 6 s |
| Save | 1 | 1 s |
| Share or Print | 1 | 2 s |
| **Total** | **7 to 15** | **8 to 19 s** |

The usability test passes if 5 of 5 real operators complete a walk-in bill under 30 s and a credit bill for a saved customer under 45 s without help.

## 9. Empty, loading and error states

| State | Pattern |
|---|---|
| Empty | A large simple icon, one plain sentence, and one primary button (e.g. "No customers yet" + "Add customer"). |
| Loading | Skeleton rows or cards in the final layout (no spinners longer than 300 ms); cached data shows immediately with a thin refresh bar. |
| Offline | Persistent amber banner "No internet. You can still make bills. They'll sync later." plus the sync pill. Features needing a connection are disabled with the reason beneath. |
| Syncing | Pill "Syncing 3…" then green "All saved ✔" for 3 s. |
| Sync problem | Pill turns red "1 needs attention", which opens a list with a plain reason and Retry/Fix. |
| Field error | Red text under the field with an icon (e.g. "Enter weight more than 0"). Focus moves to the field. |
| Server error | Full-screen `ErrorState`: "Something went wrong. Your work is safe." with **Try again**, and a small "Error code: 7F3A" for support. |
| Session expired | A sheet "Please login again" that keeps unsent work in the outbox. |
| Permission | "Only the owner can do this" with a Back button. |

All messages are keyed by error code, written at roughly a grade-5 reading level, in both languages.

## 10. Hindi and English handling

- Toggle `हिं | EN` is visible on Login and in the top bar. The choice is saved per user and per device, and default is Hindi for new users (owner can change).
- All UI strings live in `locales/hi.json` and `en.json`. CI fails if keys differ. No string is built by concatenation (full-sentence keys with named placeholders), since Hindi word order differs.
- Layouts allow ~30% longer Hindi text: no fixed-width buttons, labels wrap to 2 lines, and tab labels are ≤ 10 characters in both languages.
- **Digits:** Western digits (0–9) in both languages, as is common in Indian commerce. **Currency:** `₹` with Indian grouping (`₹1,23,456`) via `Intl.NumberFormat('en-IN')`. **Dates:** DD/MM/YYYY and 12-hour time. **Weight:** "42.5 kg / 42.5 किग्रा".
- Service, work-type names and customer names are stored with Hindi and English where relevant. Customer names are free text in either script. Search is case-insensitive and ignores spaces.
- Bills print in Hindi, English, or both (per Settings). The font used on PDF is bundled Noto so conjuncts render properly.
- Voice and icons: every icon has a visible text label.

## 11. Accessibility

- WCAG 2.2 AA contrast minimum; key numbers (amount, balance) at ≥ 7:1.
- Text scales with the system font size to 200% without clipped content. Layout supports portrait only in v1.
- Semantic HTML, `aria-label` on icon buttons and each number-pad key ("seven"), `aria-live="polite"` for the amount and sync pill, and visible focus rings (3 px primary-dark) for keyboard/switch users.
- Status is never color-only. Errors persist until dismissed (no vanishing error toasts). Respect `prefers-reduced-motion` and use only subtle transitions (< 150 ms).
- Touch only: no drag, pinch, hover or long-press requirements. Single-tap alternatives for everything.
- Haptic feedback is optional (Settings toggle). Sunlight mode is the default high-contrast theme.

## 12. Performance budget (target: Android 8+, 2 GB RAM, Snapdragon 4xx class, 3G ≈ 400 kbps, 400 ms RTT)

| Metric | Budget |
|---|---|
| Critical JS (login + New Bill route), gzip | ≤ 120 KB |
| Total precached app shell, gzip | ≤ 250 KB |
| CSS, gzip | ≤ 20 KB (Tailwind purge) |
| Web fonts | 0 KB (system fonts) |
| Images | 0 on critical path; icons are inline SVG sprite (≤ 15 KB); logo ≤ 100 KB, lazy |
| First load on throttled 3G | LCP ≤ 3.5 s, interactive ≤ 5 s |
| Repeat load (service worker) | interactive ≤ 1.2 s, works with no network |
| Bill save (local) | ≤ 100 ms to UI feedback; online round-trip p95 ≤ 800 ms on 3G |
| API (server time) | p95 ≤ 200 ms for reads, ≤ 300 ms for bill create |
| List payloads | 20 rows per page, ≤ 10 KB gzip |
| Memory | JS heap ≤ 60 MB in a normal session; no long tasks over 100 ms on number-pad input |

Techniques: route-level code splitting (reports, settings, staff are lazy); no moment/lodash/chart/UI libraries; `React.memo` for list rows; virtualization not needed at 20-row pages; HTTP/2, Brotli at Nginx; long-cache immutable hashed assets; `Cache-Control: no-cache` for `index.html` and `sw.js`; preconnect omitted (same origin); and the API returns only needed fields. Lighthouse CI fails the build when budgets are exceeded.

## 13. PWA install experience

Web manifest with name "Golden Mill", `display: standalone`, theme color `#B45309`, maskable icons (192/512), portrait orientation. After a user's second successful bill, show a friendly "Add to Home Screen" card with a one-tap button (using `beforeinstallprompt`) and a 3-picture help for browsers without it. An in-app "New version available, Update" bar appears when the service worker has a new build, and never reloads mid-bill.
