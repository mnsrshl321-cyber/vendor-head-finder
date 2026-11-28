# Vendor Head Finder

Type a vendor name and see the three heads it is booked under:

1. **Vendor name** (as on the invoice)
2. **Petty cash working** (month-wise petty cash head)
3. **General ledger** (the GL account)

Matching is fuzzy, so misspellings ("mariya"), partial names ("keys prod") and aliases ("Malaika") still find the vendor.

## Example data
The page ships with one example row: **Maria → Keys Production → Advance from Customer**.
Replace it with your real list in the `BUILT_IN` array near the top of the script in `index.html`:

```js
{ vendor: "Maria", aliases: ["Ms. Malaika - Maria"], petty: "Keys Production", gl: "Advance from Customer" }
```

You can also paste rows from Excel on the page (Vendor, Also known as, Petty cash head, GL head). Pasted rows are saved in that browser only.

## Run it
Open `index.html` in any browser. No install or server needed.
To host it, enable GitHub Pages: Settings → Pages → Deploy from branch → `main` / root.
