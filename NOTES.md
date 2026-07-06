# Notes

## 1. One fix explained: the double-booking bug

`dates_overlap` only checked whether the *new* booking's start date fell
inside the *existing* booking's range (`start_b <= start_a <= end_b`). It
never checked the reverse direction, so a new booking that started before
an existing one but ended inside it (or fully surrounded it) slipped
through undetected.

Fix: use the standard interval-overlap test — two ranges overlap unless
one ends before the other begins:

```python
return start_a <= end_b and start_b <= end_a
```

## 2. Failure the original code allowed (Task 1)

With the existing Canon DSLR booking of **Jan 10–15**, the original code
allowed a new booking of **Jan 5–12** for the same camera — even though
Jan 10–12 clearly overlaps. The fixed overlap check correctly rejects it
with a 409 and a message naming the conflicting booking.

## 3. AI use

I used Claude to help read through `app.py` and `index.html`, pinpoint
the four bugs, and draft the fixes. For each one I verified it myself
before trusting it:

- **Double-booking**: reproduced the exact "Jan 5–12 vs Jan 10–15" case
  in the running app first to confirm the bug was real, then re-ran the
  same booking after the fix to confirm it was rejected, plus tried a
  non-overlapping booking right after to make sure valid bookings still
  went through.
- **PHP 0 / undercharging**: booked a same-day rental before and after
  the fix — confirmed it showed PHP 0.00 before, and the correct
  1-day rate after.
- **Maintenance rule**: confirmed the HD Projector could be booked and
  still showed as available before the fix; confirmed it disappeared
  from the dropdown and got rejected after.
- **Frontend price bug**: changed only the end date before and after the
  fix and watched whether the total field updated.

I didn't commit any fix until I'd personally reproduced the bug and
re-tested the fix in the running app.