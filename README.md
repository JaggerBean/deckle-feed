# Deckle price feed

Data files the Deckle app downloads to keep card prices current. Rebuilt
once a day; this repository always holds a single commit.

- `manifest.json` — what is current, with the size and SHA-256 of each file
- `prices.tsv.gz` — every price, keyed by printing
- `catalog.db.gz` — the full card catalog (SQLite), refreshed about weekly

## Where the data comes from

- Magic: The Gathering card data and prices: [Scryfall](https://scryfall.com)
- Yu-Gi-Oh! card data: [YGOPRODeck](https://ygoprodeck.com)
- Yu-Gi-Oh! prices: [TCGCSV](https://tcgcsv.com) (TCGplayer) and YGOPRODeck
- Prices are those published by TCGplayer and Cardmarket. They are
  estimates, not offers to buy or sell.

Deckle is unofficial Fan Content permitted under the Fan Content Policy.
Not approved/endorsed by Wizards. Portions of the materials used are
property of Wizards of the Coast. ©Wizards of the Coast LLC.

Yu-Gi-Oh! is a trademark of Shueisha and Konami. Deckle is not affiliated
with or endorsed by Konami.
