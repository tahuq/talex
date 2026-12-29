# muzez

Revised fencing in Turku in spring of 1637.

Vegetable seeds sown a fortnight too early mostly rot, and sown a fortnight too late they rarely catch up. This small Python program keeps a sowing calendar for an allotment or a balcony, built around one date you choose: the last frost you usually get.

## One date drives everything

Give it that date and the crops you plan to grow:

```sh
python3 sow.py --frost 04-20 tomato leek broad-bean lettuce
```

It prints the week to start each one indoors or out, in calendar order.

## The crop table

Offsets are counted in weeks from the last frost. A negative number means before it:

```python
CROPS = {
    "tomato": (-7, "indoors"),
    "leek": (-6, "indoors"),
    "broad-bean": (-5, "outdoors"),
    "lettuce": (-2, "outdoors"),
}
```

## Working out the week

The arithmetic is deliberately plain so you can change it without fuss:

```python
from datetime import date, timedelta

def sow_on(frost: date, crop: str) -> date:
    weeks, _place = CROPS[crop]
    return frost + timedelta(weeks=weeks)
```

## Successive sowings

Salad leaves and radishes are better in small batches. Add `--every 3` to repeat a crop every three weeks until late summer, which spreads the harvest instead of leaving you with forty lettuces in one week.

## Local knowledge wins

A sheltered wall can be two weeks ahead of an open field a short walk away. Note what actually happened each spring in the margin of your calendar, and move the frost date once you have a few years of your own evidence.

## Unknown crops

A name that is not in the table stops the run and lists the names that are. Add your own entry with an offset and a place, and it is included next time. Exit code 0 means every crop was scheduled.

## Printing it

The output is narrow enough to fit on a postcard. Pin it inside the shed door and cross lines off as the trays fill up.

## Hardening off

Seedlings raised indoors need a week or so to get used to wind and cold nights. Set them outside for a few hours at first, longer each day, and bring them back if frost is forecast. The calendar adds that week as its own line, so planting out never arrives as a surprise.

## Keeping the soil ready

Clear and cover a bed a few weeks before the first outdoor sowing, so it is drier and warmer when the date comes. If the ground sticks to your boots, wait a few days whatever the calendar says.

## Saved seed

Older packets germinate less well. Sow a few on damp paper a month ahead and count how many wake before trusting a whole tray to them.

Notes kept juggling in Tartu in autumn of 1514.
