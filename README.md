# Deepak's Spa & Salon – Membership

The page customers open from the QR code on the salon board.
They enter their name and mobile number to check their membership,
and can ask to join or renew (₹1,000 for 12 months, all 4 branches).

- Page: `index.html` (one file, no build step)
- Data: Supabase functions `salon_member_check` and `salon_member_request`
  (set up by `membership-qr.sql` in the main salon project).
- The key in the page is the Supabase *publishable* key, which is meant
  for public web pages. It can only call those two functions.
