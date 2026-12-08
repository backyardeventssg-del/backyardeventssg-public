# Custom booth options and selected dates

Admin can add 1–36 options, rename or remove them, and set size, chairs and a daily price. Existing weekend/full-week options retain their package prices until explicitly converted. No existing event or booking is rewritten by deployment.

Vendors choose one or more dates, including non-consecutive dates. The server validates each date against the event and Singapore's current date, rejects duplicate dates, and calculates the total in cents from the saved price, date count and whole-number quantity. Submitted totals are ignored.

Capacity remains one shared event limit across booth types, applied separately to each selected day. A request goes to Waitlist if any requested day is full. Approval, payment-link creation, terms acceptance, payment confirmation and waitlist alerts use the same daily capacity rule. Old weekend/week bookings conservatively reserve every event day because their original individual dates were not recorded.

Selected dates are saved as a readable `Dates: YYYY-MM-DD, YYYY-MM-DD` duration snapshot in the existing booking record. Old durations and totals remain unchanged. This requires no database migration. An event with bookings cannot have its dates shifted; create a separate event instead.

## Code locations

- `lib/daily-booking.js`: daily quotes, date validation and common atomic SQL capacity predicates.
- `functions/api/[[path]].js`: authoritative quote, atomic booking insertion and public availability by date.
- `lib/booking-policy.js`: approval and verified payment capacity checks.
- `lib/payment-review.js`: checkout agreement eligibility on selected dates.
- `public/index.html`: option selection, date checkboxes and calculated preview total.
- Admin `admin-site/public/index.html`: editable option list and daily/legacy pricing fields.
- Admin `admin-site/functions/api/[[path]].js`: option validation, daily peak capacity and payment-link checks.
- Admin `admin-site/lib/waitlist.js`: selected-day availability and duplicate-alert protection.

## Verification

`node --test tests/audit.test.mjs tests/calendar-ended.test.mjs preview/shared/test.mjs`: 208 passed, zero failed, four existing TODO entries for external/manual checks. Generated test copies compile both browser scripts. Tests cover custom names, one option, invalid dates/rates, non-consecutive dates, cents, preserved booking totals, overlapping and separate-day capacity, concurrent requests, legacy reservations, approvals, payments and waitlist alerts.

Provider calls in these tests are simulated. This run does not certify a real-money payment or real email delivery. Existing live provider configuration is unchanged.

## Owner steps

Open admin → Add an event (or edit an event) → Add a booth option. Enter its name, size, chairs and Price per day. Add more options if needed. Existing options show Keep existing package prices; select Per day and enter a price to convert future bookings. Vendors select their dates on the public booking form.
