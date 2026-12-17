# Fortyish holiday calendar

The shared holiday calendar the Fortyish app reads. The app only downloads `holidays.json`; it sends nothing back.

## Updating the dates

1. Open `holidays.json` on github.com and tap the pencil (Edit).
2. Add one entry per observed day off:

   ```json
   { "name": "Memorial Day", "year": 2028, "date": "2028-05-29" }
   ```

   - `name`: shown in the app.
   - `year`: the schedule year it was published for (New Year's Day observed on Dec 31 belongs to the next year's schedule).
   - `date`: the observed day off, `YYYY-MM-DD`.
3. Change `updated` to today's date and commit.

Apps add new dates automatically or ask first, depending on each person's setting. Dates already in someone's calendar are skipped, and nothing is removed from their calendar if you delete an entry here.

Keep only holiday dates in this repository: it is public.
