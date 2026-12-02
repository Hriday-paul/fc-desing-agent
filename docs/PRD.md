## Overview

Design the complete church operations app: one member mobile app, a driver mode, an admin web panel and a small desktop print agent. The goal is to move travel, transport, media, badges and baptism records out of email and SharePoint into one place.

- **Client:** First Church (name to confirm), 500,000+ subscribers worldwide.
- **Surfaces:**
  - Mobile app (iOS + Android), 430 × 932 frames (decided; was 390 × 844): members, guests, auxiliary members, ministers, travel team on the go.
  - Driver mode inside the mobile app, switched by role.
  - Admin web panel, 1440 × 1024 frames.
  - Desktop print agent (Windows/Mac), 960 × 640 frames.
- **Design goals:**
  - Simple enough for elderly members: large tap targets (min 48 px), body text 16 px+, plain labels.
  - Location-aware everywhere: media, uploads, printing, transport all default to the user's location.
  - Every status visible: request, approval, booking, badge and print states shown as clear chips.
  - Everything documented in-app: chat and change proposals replace email.

**How to use this PRD with Claude / Figma:** work one section at a time. Paste the Design system section first, then one module section per prompt, e.g. "Using this design system, create the Travel screens in Figma". Each module lists its screens, the content on each, and the states to draw.

## Roles and surfaces

The home screen and admin menu change by role; design one variant per role where noted.

| Role | Surface | Sees |
| --- | --- | --- |
| Guest | Mobile | Baptism registration only |
| Member (pending approval) | Mobile | "Awaiting approval" screen only |
| Member | Mobile | Home, media, transport pickup, auxiliaries, baptism, documents, donations, profile |
| Auxiliary member | Mobile | Member + work-travel requests + badge status |
| Minister | Mobile | Auxiliary member + rental vehicle option |
| Manager | Mobile + Admin | Approve team travel, request badges, submit group (contractor) travel |
| Contractor | Mobile | Own trips and itinerary only |
| VIP | Mobile | Transport with VIP drivers only |
| Driver / VIP driver | Mobile (driver mode) | Passenger pool or VIP riders, map, chat |
| Media uploader | Mobile + Admin | Upload audio to own location |
| Travel team | Admin | Requests, bookings, itineraries, documents, visa notices, chat |
| Security / badge team | Admin | Badge requests, create and print |
| Baptism committee | Print agent + Admin | Print queue for their event |
| Super admin | Admin | Everything, incl. approvals, groups, broadcasts, payments |

## Design system

Build these foundations and components first, as Figma variables and components, before any screen.

**Style:** calm, respectful, modern. Lots of white space, rounded cards (12 px radius), soft shadows. Light mode required; dark mode optional.

**Colors (variables):**

| Token | Use | Suggested |
| --- | --- | --- |
| primary | Buttons, active tab, links | Logo navy #1F2F5C (decided; see DESIGN.md) |
| secondary | Highlights, badges | Warm gold #C9A227 |
| accent | Brand accent (not for status) | Logo crimson #A4161A |
| success | Approved, printed, on time | #16A34A |
| warning | Delayed, pending, awaiting | #D97706 |
| danger | Cancelled, rejected, emergency | #DC2626 |
| neutral 50–900 | Backgrounds, text, borders | Slate scale |

**Type:** Manrope (decided). H1 28, H2 22, H3 18, body 16, caption 13. Minimum 16 for body on mobile.

**Spacing:** 4-pt grid (4, 8, 12, 16, 24, 32). Mobile side margin 24 (decided; was 16); 64 for top clearance under the status bar. Admin 12-column grid, 24 gutter.

**Core components:**

- Buttons: primary, secondary, ghost, destructive; sizes L (48) and M (40); loading and disabled states.
- Inputs: text, email, phone, date, dropdown, search, file upload, text area; error and helper text.
- Status chip: Pending, Approved, Rejected, Booked, Delayed, Cancelled, Printed, Ready for pickup.
- Cards: module tile, trip card, passenger card, audio card, document row, notification row.
- Navigation: mobile bottom tab bar (5 items), top app bar with back, admin sidebar + top bar.
- Chat: message bubble (sent/received), system message, **change-proposal card with Accept / Decline**.
- Map: pin (pickup point), driver car marker, rider marker with **movement dots trail**.
- Priority alert modal (full-screen emergency popup) and toast.
- Audio player: mini player bar and full player.
- Data table (admin) with filters, bulk select, row actions, pagination.
- Empty state, loading skeleton, error state, offline banner.
- Stepper / timeline for request status (Submitted → Manager approved → Booked).

## Navigation and screen inventory

Mobile uses a 4-tab bar (decided; was 5): **Home, Travel, Media, Profile**. Notifications open from the bell on Home. Other modules open from Home tiles. Admin uses a left sidebar with one item per module.

**Mobile app**

- Onboarding: Splash, Welcome, Sign in, Sign up, Email verify, Location permission, Membership form, Awaiting approval, Guest baptism entry
- Home: Home (per role), Priority alert modal
- Media: Media home, Location picker, Audio list, Full player, Upload audio (uploaders)
- Auxiliaries: My auxiliaries, Browse, Auxiliary detail, Apply form, Application status
- Badge: Badge status, Badge request (manager)
- Travel: My trips, New travel request, Request status, Trip detail / itinerary, Travel chat with change proposal, Group travel request (manager), Approvals (manager)
- Transport: Request pickup, Pickup status, Driver assigned + live map, Rider–driver chat, Find nearest car
- Driver mode: Passenger pool, Passenger detail, My pickups, Live map navigation, Chat, VIP rider list
- Documents: My documents, Document viewer, Upload document, Visa notice detail
- Baptism: Registration form, Confirmation (emailed / will print), My certificate, Anniversary card
- Donations: Donations disabled state, Give (later)
- Notifications: List, Detail
- Profile: Profile, Edit, Household members, Settings

**Admin web panel**

- Dashboard, Members & approvals, Groups & roles, Auxiliaries, Travel requests, Bookings & itineraries, Group/contractor travel, Travel chat, Visa notices, Transport dispatch, Drivers & vehicles, Media library & uploaders, Badges, Badge printers, Baptism records & print queue, Certificate template, Notifications & broadcast, Payments settings, Locations, Settings

**Desktop print agent**

- Sign in, Select event/location, Print queue, Printer settings, Print history

## Mobile: onboarding and access

Three ways in: Microsoft 365 SSO, email, or guest (baptism only). New email members wait for admin approval.

1. **Splash:** logo, church name.
2. **Welcome / sign in:**
   - Primary button "Continue with Microsoft 365" (for church 365 accounts).
   - Email + password fields, "Sign in", "Forgot password", "Create account".
   - Text link "Continue as guest (baptism registration)".
3. **Sign up:** first name, last name, email, phone, password, church location (dropdown).
4. **Check your email:** "We sent a verification link to \[email\]"; Resend link; Open mail app.
5. **Location permission:** explains why (local audio, pickups, badge and certificate printing); Allow / Not now.
6. **Membership details form:** address, date of birth, home church location, **household members** (add child/spouse rows: name, relation, DOB), Submit.
7. **Awaiting approval:** illustration, status chip "Pending review", "An admin will review your membership". States: Pending, Approved (go to Home), Rejected (reason + contact).
8. **Guest entry:** short explainer → Baptism registration form. Guest home shows only the Baptism tile.

States to draw: wrong password, email not verified, SSO error, no internet.

## Mobile: home, notifications, profile

Home is a role-based dashboard of module tiles plus "what needs my attention" cards.

**Home**

- Greeting + location chip (e.g. "New York").
- Attention cards: upcoming trip, pickup today, change proposal waiting, new document, badge ready.
- Module tiles: Media, Travel, Transportation, Auxiliaries, Baptism, Documents, Donations. Hide tiles the role can't use.
- Baptism anniversary card on the anniversary date: "It's been 1 year since your baptism on \[date\]".
- Variants: Guest, Member, Auxiliary member, Minister, Manager, Driver (switch to driver mode).

**Priority alert modal (NOT designed; the user removed it from the Figma scope):** full-screen on app open, red/amber header, title (e.g. "Transportation cancelled today"), message, sender, time, "I understand" button. Must be dismissed to continue.

**Notifications**

- List grouped Today / Earlier, filter tabs: All, Travel, Transport, Documents, Church.
- Row: icon, title, one line, time, unread dot, priority tag.
- Detail with deep-link button (e.g. "View trip").

**Profile**

- Photo, name, member ID, location, roles (chips: Minister, Security, Uploader).
- Sections: Personal info, Household, My auxiliaries, Badge, Baptism certificate, Documents, Settings, Sign out.
- Edit profile with photo upload (crop to square; guidance "clear face photo for badges").

## Mobile: media (audio)

Listeners see their own location's services first and can switch to any other location worldwide.

1. **Media home:** location dropdown at top (default = user's location, e.g. "Bangladesh – Dhaka"), search, "Latest services" list, categories (Sunday service, Bible study, Convocation).
2. **Location picker:** searchable list grouped by country/continent; current location pinned on top.
3. **Audio list:** card per recording: title, date, minister/speaker, duration, location, play button.
4. **Full player:** artwork, title, location, progress bar, play/pause, ±15 s, speed (1x–2x), download for offline (optional), share.
5. **Mini player:** persistent bar above the tab bar while audio plays.
6. **Upload audio (uploaders only):**
   - Location field locked to the uploader's permitted location(s).
   - Pick file, title, date, speaker, category, Upload.
   - Progress bar, success, failed + retry.

States: no audio for this location yet, buffering, offline.

## Mobile: auxiliaries and badges

Joining an auxiliary collects the photo and ID details that badges and work travel need.

**Auxiliaries**

1. **My auxiliaries:** tabs Active / Applications; card shows name, role, location, status chip, "Badge required" tag.
2. **Browse auxiliaries:** list with search (Security, Transportation, Choir, Media…).
3. **Auxiliary detail:** description, manager, location, badge required yes/no, "Apply to join".
4. **Apply form:** profile photo (required if badge needed), ID details, skills/notes, availability, Submit.
5. **Application status:** stepper Submitted → Under review → Approved / Rejected.

**Badge**

- **Badge status card** (in profile and auxiliary detail): badge preview (photo, name, auxiliary, ID), stepper Requested → Approved → Printing → **Ready for pickup** → Collected, pickup location + address.
- **Manager: Request badge:** select member(s), reason (New / Lost / Replacement), notes, Submit.
- Empty state: "This auxiliary doesn't need a badge".

## Mobile: travel

Four traveler types share one Travel tab; the request form and approval path change by role.

1. **My trips:** tabs Upcoming / Requests / Past. Trip card: destination, dates, mode icon, status chip, unread chat badge.
2. **New travel request** (auxiliary members, ministers):
   - Church purpose, origin city, destination, departure date, return date.
   - Mode: Flight / Train / Bus / Personal.
   - Needs: Flight, Hotel, Ground pickup, **Rental vehicle (ministers only)**.
   - Accessibility: wheelchair ramp, accessible shuttle; notes. Submit.
3. **Request status:** stepper Submitted → Manager approved → Travel team booking → Booked (or Rejected with reason).
4. **Trip detail / itinerary:**
   - Flight card (airline, flight no., times, live status: On time / Delayed / Cancelled).
   - Hotel card, rental car card, group confirmation number (group trips).
   - Trip documents, visa notice banner, pickup section, "Message travel team".
5. **Travel chat (NOT designed in Figma; the user removed the private travel-team chat; only the group chat for group trips exists):** thread with travel team; system messages for each status change.
   - **Change proposal card:** "Can't book 12 Dec. Proposed: 13 Dec, Flight EK585", buttons **Accept / Decline**, then status shown on the card.
6. **Self-booked member:** "Add my itinerary" form (flight/train/bus number, date) to request pickup only.
7. **Manager: Approvals:** list of team requests, detail, Approve / Reject with comment.
8. **Manager: Group travel request** (contractors): organization, pre-filled roster with checkboxes, trip details, Submit (auto-approved label).

## Mobile: ground transportation (rider)

Riders must always know who is picking them up and where the driver is.

1. **Request pickup:** itinerary/flight/train/bus number, arrival date and time (auto-filled from tracking if possible), pickup point (terminal/gate), passengers, accessibility needs, Submit.
2. **Pickup status:** stepper Requested → Driver assigned → On the way → Arrived → Completed; live arrival status of the flight.
3. **Driver assigned + live map:**
   - Google Map with pickup pin, driver car marker, rider position.
   - Bottom sheet: driver photo, name, vehicle, plate, ETA, Call, Chat.
   - Banner if the rider walks away from the pickup point: "You're moving away from Block A".
4. **Rider–driver chat:** quick replies ("I've landed", "At baggage claim", "Running late").
5. **Find nearest car:** shown if the booked pickup is missed due to delay; list of available drivers nearby, Request.
6. **VIP variant:** gold accent, only assigned VIP driver shown, no pool messaging.

States: no driver yet, flight delayed (amber banner with new time), cancelled, GPS off.

## Driver mode

Drivers pick passengers from an arrival pool by flight and capacity, and see delays before they happen.

1. **Passenger pool:** grouped by arrival time and flight/train/bus (e.g. "EK585 • 9:00 PM • 20 passengers").
   - Vehicle capacity shown at top ("Seats: 2 of 5 left").
   - Each passenger row: name, photo, flight, pickup point, accessibility icons, checkbox.
   - **Warning tag under the name:** "Flight delayed +2h" (amber) or "Cancelled" (red); tap opens detail.
   - "Confirm pickups" button.
2. **Passenger detail:** trip status timeline, original vs new arrival time, contact, chat.
3. **My pickups:** today's list, status per rider (Waiting / Picked up / No-show).
4. **Live map:** route to pickup point, rider marker with **movement dots trail** from the assigned point to their actual position, ETA, "I've arrived".
5. **Chat** with each rider.
6. **VIP driver variant:** no pool; only assigned VIP riders; "VIP" gold label; hidden from general dispatch.
7. ~~Availability toggle: Online / Offline~~ (removed at the user's request; a signed-in driver is always available). Driver app tabs: Home, Transports, Messages, Profile.

## Mobile: documents, baptism, donations

**Documents**

1. **My documents:** filter by trip or type (Itinerary, Ticket, Hotel, Visa, Other); row shows icon, name, trip, added by (Me / Travel team), date, "New" tag.
2. **Document viewer:** PDF/image preview, download, share.
3. **Upload document:** pick file, type, link to trip (optional), Save.
4. **Visa notice detail:** destination (e.g. Mauritius), requirement text, "Apply for iVisa" link button, deadline, Mark as done.

**Baptism**

1. **Registration form:** first name, last name, address, phone, date of baptism, location/event, minister; question "Do you have an email address?" Yes → email field / No.
2. **Confirmation:** two variants: "Your certificate has been emailed to \[email\]" or "Your certificate will be printed here today".
3. **My certificate:** certificate preview (client's template), download, share.
4. **Anniversary card:** on Home and profile, celebratory style.

**Donations**

- **Disabled state now:** "Online giving is coming soon".
- Later design (optional): amount presets, fund (tithe/offering/building), one-time/recurring, pay via chosen gateway, receipt.

## Admin web panel

Left sidebar, top bar with global search, location filter and profile. Every list is a data table with filters, status chips and row actions.

| Screen | Key content and actions |
| --- | --- |
| Dashboard | Counts: pending members, travel requests, arrivals today, delayed flights, badges to print, print queue; recent activity |
| Members & approvals | Table of pending/approved/rejected; detail drawer with household; Approve / Reject with reason |
| Groups & roles | Create group (uploaders, rental-eligible, contractors, auxiliaries), add/remove members, assign roles: Minister, VIP, Driver, VIP driver, Uploader + location, Travel team, Badge team |
| Auxiliaries | List, create/edit, "Requires badge" toggle, manager, applications to approve |
| Travel requests | Kanban or table: Submitted → Manager approved → Booking → Booked; filter by type (member, auxiliary, minister, group) |
| Booking & itinerary editor | Add flight, hotel, rental car, group confirmation number; attach documents; send to traveler |
| Travel chat | Inbox of threads; send message or **change proposal** (new date/flight) and see Accepted/Declined |
| Visa notices | Pick destination/trip, write notice + link, deadline, send to all travelers on it; see who completed |
| Transport dispatch | **Map + list:** live drivers, arrivals by flight, delayed/cancelled warnings, unassigned riders; click driver to track in real time; assign/reassign |
| Drivers & vehicles | Drivers, vehicles, capacity, VIP flag (VIP drivers greyed out of general pool) |
| Media library | Locations tree, audio per location, upload, edit, delete, uploader permissions per location |
| Badges | Requests table: Approve, **Create Badge** (sends to badge system), choose printer (auto by location), status |
| Badge printers | Printers by region, online/offline, vendor ID |
| Baptism | Records, events (city + date), certificate status (Emailed / Queued / Printed / Failed), reprint |
| Certificate template | Upload client design, map dynamic fields, preview |
| Notifications & broadcast | Compose: audience (all, location, trip, service), **priority** (Normal / High popup), schedule, send; history |
| Payments | Gateway selector (Authorize.net, Square, PushPay, PayPal), keys, on/off toggle (off now) |
| Locations & settings | Church locations worldwide, admins, audit log |

## Desktop print agent

A small laptop app for the baptism committee (and regional badge stations) that prints queued jobs automatically once online.

1. **Sign in:** email + password or Microsoft 365.
2. **Select event / location:** list of today's baptism events (e.g. "Hong Kong • 12 Dec") or auto-detected location; Confirm.
3. **Print queue (main screen):**
   - Top: connection status (Online / Offline), printer status (Ready / Out of paper / Not found), "Auto-print ON" toggle.
   - Table: name, certificate type, received time, status (Queued / Printing / Printed / Failed).
   - Row actions: Preview, Print now, Reprint. Bulk "Print all".
4. **Printer settings:** select printer, paper size, test print.
5. **Print history:** today's printed jobs with count.

States: offline with jobs waiting ("Will print when connected"), print failed + retry, empty queue.

## Flows, deliverables and open questions

**Prototype these flows in Figma** (click-through for the client review):

1. Email sign-up → verify → membership form → awaiting approval → home.
2. Auxiliary member travel request → manager approves → travel team proposes date change → member accepts → itinerary.
3. Arrival: driver picks passengers from pool → flight delay warning → rider live map with movement dots → pickup complete.
4. Baptism without email (guest) → queued → auto-printed in the print agent.
5. Manager requests badge → security approves → Create Badge → ready for pickup.
6. Admin sends high-priority broadcast → popup on app open.

**Deliverables checklist**

- [ ] Design system page (variables, type, components with states)
- [ ] Mobile: all screens in the inventory, light mode
- [ ] Driver mode screens (standard + VIP)
- [ ] Admin panel screens
- [ ] Print agent screens
- [ ] Empty, loading, error and offline states per module
- [ ] Prototype links for the six flows

**Open questions before final design**

- [ ] Church's official name, logo and brand colors (replace suggested palette)
- [ ] Baptism certificate design file
- [ ] Badge layout and vendor ("Tolaris" / "Express Entry") screens to match
- [ ] Shuttle service scope
- [ ] Do ministers' trips need manager approval?
- [ ] Can every document exist without a trip, and can users upload their own?
- [ ] Dark mode required?
