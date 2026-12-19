# NYANSATEK Hotel & Lodge

Room board, bookings, check-in and check-out, charges to the room, invoices, and payments by cash, Mobile Money and card.
Served at https://webstar-7.github.io/hotel/ and sold through https://nyansatek.systems/product-hotel.html (GH₵500/month, GH₵5,000/year).

- **Live edition** (default): owners sign in with their email, staff with a username the owner creates in Settings › Users.
  Roles: Manager (everything, including Rooms setup) and Front desk. Data lives in the shared business-apps backend in the
  nyansatek-misc Supabase project (`public.biz_*`), and a copy is kept on the device so the app works offline.
- **Demo** (`#demo`): the sample lodge, stored only in the browser. The Template Apps tile in Resources opens this.

`cloud.js` is the sign-in, sync and offline layer shared by all the business apps (the copy in the accounts repo is the original).
