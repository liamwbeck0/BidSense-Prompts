# UnitScout

UnitScout is our ARIN 121 final project. It helps storage auction bidders review listing details and photos, identify visible items, and decide what to verify before bidding.

## Prompt Development

- [Initial system prompt](system-prompt-initial.md) set the rules for identifying items from auction photos.
- [Cycle 1](system-prompt-cycle-1.md) focused on supporting each item identification with a visible clue and a confidence level.
- [Cycle 2](system-prompt-cycle-2.md) separated readable label text from visual clues when identifying an item’s brand or model.
- [Cycle 3](system-prompt-cycle-3.md) added rules for matching items across photos to avoid double-counting.
- [Cycle 4](system-prompt-cycle-4.md) added a **Before Pricing** check for each item to show what a bidder would need to verify before estimating resale value.
- The [Build prompt](build-prompt.md) contains the instructions we used to create the Bid13 listing importer in Google AI Studio.

## Application Code

[UnitScout-Build](https://github.com/liamwbeck0/UnitScout-Build) contains the final application source code and local setup instructions.

Website
https://unitscout-570445924473.us-east1.run.app
