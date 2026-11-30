# BestCard card art

Card images for the [BestCard](https://github.com/KingDavidKo/BestCard) app, for cards the
[OpenCard DB](https://github.com/thedavidweng/opencard-db) directory has no image for.

The app loads them through jsDelivr:

```
https://cdn.jsdelivr.net/gh/o2duo/bestcard-card-art@main/cards/<id>.png
```

## Adding a card

1. Find the card's id in [MISSING.md](MISSING.md) (it is the OpenCard DB id, e.g. `ca-rogers-red-mastercard`).
2. Save the front of the card as `cards/<id>.png`:
   - landscape, cropped to the card edges (about 1.59:1),
   - no wider than 600 px.
3. Note where the image came from in [SOURCES.md](SOURCES.md).
4. Commit and push. jsDelivr caches `@main` for up to a day; to see a new image sooner, open
   `https://purge.jsdelivr.net/gh/o2duo/bestcard-card-art@main/cards/<id>.png`.

## Copyright

Card artwork belongs to the issuing banks and is shown only to identify the card.
