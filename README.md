# eBay listings backup checker

A single-page tool that reads the listings CSV you download from eBay Seller Hub and shows what's missing, such as photos, descriptions or item specifics. Use it before you end listings or move to an alternative to eBay.

**[Open the checker](https://salonijain-svg.github.io/ebay-listing-backup-check/)** (there's sample data if you don't have a file yet)

## What it does

- Finds the header row and recognizes common column names (item number, title, custom label/SKU, quantity, price, condition, category, UPC/EAN/ISBN/MPN/ePID).
- Warns you when a spreadsheet app has shortened item numbers (for example `1.23457E+11`), so you don't get wrong eBay links.
- Flags gaps: no description, photo, item specifics or shipping columns; listings with no SKU; duplicate SKUs; quantity 0; listings with no product ID.
- Exports two CSVs:
  - `ebay-backup-worklist.csv`: one row per listing, with item number, SKU, title, eBay link and empty "saved?" columns to track photos, descriptions and item specifics.
  - `clean-catalog.csv`: title, SKU, price, quantity, condition, category, product IDs and the original item number, with eBay-only columns removed.

## Privacy

Everything runs in your browser with plain JavaScript (`index.html`, no dependencies, no build step). The file is never uploaded, and the page makes no network requests with your data. Exported cells that start with `=`, `+`, `-` or `@` are prefixed with `'` so spreadsheets don't run them as formulas.

## Run it locally

Download `index.html` and open it in any modern browser. For the most reliable result, use the file straight from eBay without opening it in Excel first.

## Contributing

If your export uses a column name the checker doesn't recognize, open an issue with the **column header only** (please don't paste listing data). Pull requests welcome.

## Disclosure

Published by Saloni Jain, who works on the marketing team at TrueGether, an online marketplace. The live page mentions TrueGether in one section, and you can read [what TrueGether offers sellers coming from eBay](https://www.truegether.com/eBayAlternative.html). The tool itself works the same whichever marketplace you use.

eBay is a trademark of eBay Inc. This project is not made or endorsed by eBay.

## License

MIT, see `LICENSE`.
