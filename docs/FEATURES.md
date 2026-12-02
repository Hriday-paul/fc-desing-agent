# Features and visibility rules

Single source of truth for what each role sees. Design (Figma) and back-end follow this file.

## Three layers
| Layer | Question | Controlled by | Effect |
|---|---|---|---|
| 1. Roles and groups | May this person use it? | Admin: Groups & roles | Tabs, tiles, quick actions and cards appear or are hidden. One person can hold several roles. |
| 2. Feature switches | Is it turned on for the church? | Super admin: Settings > Features | Global on/off: Donations (off), Shuttle (off, scope TBD), Rental vehicle (per group or person), Find nearest car, Audio download, Anniversary reminders. |
| 3. Live status | What is happening now? | The system | Decides which attention cards show and in what order. |

Show an item only if **role allows AND switch is on**. Several roles = union of what each allows; never duplicate a tile. Features that are switched off by the admin are hidden everywhere (Donations is off and has no Home card for now). Driver / VIP driver adds a "Switch to driver mode" entry instead of mixing driver screens into rider Home.

## Role x feature matrix (mobile)
| Feature | Guest | Pending | Member | Aux. member | Minister | Manager | Contractor | VIP |
|---|---|---|---|---|---|---|---|---|
| Baptism request / certificate | yes (only this) | - | yes | yes | yes | yes | - | - |
| Awaiting-approval screen | - | yes (only this) | - | - | - | - | - | - |
| Media: listen | - | - | yes | yes | yes | yes | - | - |
| Media: upload (uploader flag + location) | - | - | flag | flag | flag | flag | - | - |
| Travel: add own itinerary (self-booked) | - | - | yes | yes | yes | yes | - | - |
| Travel: work-travel request | - | - | - | yes | yes | yes | - | - |
| Rental vehicle option | - | - | - | - | yes (or eligible group) | eligible | - | - |
| Travel: own trips and itinerary only | - | - | - | - | - | - | yes | - |
| Approvals, group (contractor) travel | - | - | - | - | - | yes | - | - |
| Transportation (rider) | - | - | yes | yes | yes | yes | own trips | VIP drivers only |
| Auxiliaries | - | - | yes | yes | yes | yes | - | - |
| Badge status / badge request | - | - | - | if auxiliary needs badge | same | request for team | - | - |
| Documents, visa notices | - | - | yes | yes | yes | yes | yes | yes |
| Donations (switched off; no Home card) | - | - | off | off | off | off | - | - |
| Notifications (bell on Home), Profile | - | - | yes | yes | yes | yes | yes | yes |
| Driver mode | Driver or VIP driver flag adds a switch on Home and Profile |

## Home (attention-first), top to bottom
1. **Header**: avatar, time-based greeting, name, location chip, bell with unread dot.
2. **Notice banner**: only when an admin sent a High-priority notice. In the Notifications list a high-priority item is shown only by a red warning icon, never by a "High priority" text tag (removed at the user's request).
3. **Needs your attention**: max 3 cards, ranked, "See all" opens Notifications (also reached by the bell; there is no Alerts tab). Ranking, highest first:
   1. Pickup today or driver on the way
   2. Flight delayed or cancelled
   3. Change proposal waiting (Accept / Decline)
   4. Manager: requests waiting for approval
   5. Trip in the next 7 days
   6. Visa notice with a deadline
   7. New document added
   8. Badge ready for pickup
   9. Application or request status changed
   10. Baptism anniversary (on the date only)
   Empty: calm "You're all caught up" card.
4. ~~Quick actions~~ and ~~Latest service card~~ were both tried and removed at the user's request. Listening lives in the Media tab and the Media service card; do not add audio to Home. (`Component/Card/FeaturedAudio` is kept in Figma, unused, for possible use on the Media tab.)
5. **Services** (always shown): colorful 2-column cards, each with a tinted background, white icon tile and a one-line caption; allowed modules only. Order (decided): Travel, Transportation, Auxiliaries, Baptism, Media, Documents. Donations is NOT shown on Home (removed at the user's request; add it back only when payments go live). Tones: Media violet, Travel blue, Transportation teal, Auxiliaries orange, Baptism sky, Documents gold.
5b. **Support banner** (`Component/Promo/Support`): an illustrated promotional banner under the last Services card: navy background, headline "Need support?", "We are here to help you.", gold "Contact support" button with arrow, headset illustration on the right. Tap opens the Support page. (Chosen by the user after the small row, the custom card and the standard info banner were all rejected.) The standard `Component/Banner` is only for system notices (offline, warning, error, success), always shown to member roles (hidden for Guest and Pending). Tapping opens the **Support page**: Message us, Call our office, Email us, plus office hours; a no-internet version disables Message us. Open questions for the client: who "Message us" reaches (PRD only has a travel-team chat), and the phone, email and hours come from the admin Locations screen (location-aware).
6. **Role extras**: Driver / VIP driver get a "Switch to driver mode" card (Online / Offline) above Services; Manager gets an "Approvals" attention card with a count instead of a quick action.

Because section 3 (attention) can be empty, **it is hidden when empty** (no "all caught up" card on Home; that card is used only inside the Notifications screen). Home then starts with Services, which are always shown.

Home variants: Member, Auxiliary, Minister, Manager, Contractor, VIP, Driver switch. States: busy (attention shown), no attention, notice banner, loading, offline.

## Admin (to design later)
- Settings > Features: toggles with a last-changed audit line.
- Groups & roles: role flags (Minister, VIP, Driver, VIP driver, Uploader + location, Travel team, Badge team) and "Rental eligible" per group or person.
- Auxiliaries: "Requires badge" switch.
