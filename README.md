# Export document field checklist

Most rejected shipments are not rejected for the reason the buyer thinks. The goods are fine, the invoice is fine — what fails is a *field*: one cell in one document that does not agree with the cell next to it in another document.

Customs systems match documents against each other. If two documents disagree, the broker stops and the container waits. Demurrage is charged by the day.

Seven mismatches, ordered by what they cost:

| # | Failure | What to do |
|---|---------|-----------|
| 1 | Gross weight measured at two points (factory scale vs port scale) | Pick the port weight, use it on every document including the commercial invoice |
| 2 | HS code with a different digit count (10-digit export vs 8/6-digit import) | Put the destination-level code on the invoice |
| 3 | Consignee name differing by a legal suffix (`… GmbH` vs without) | Copy the exact registered name from the buyer's registration extract, never from their email signature |
| 4 | Incoterm stated without the named place (`FOB` vs `FOB Shanghai`) | Always write term **and** named place |
| 5 | Values appearing on a packing list (they belong on the invoice) | Remove value fields from the packing list entirely |
| 6 | Origin declaration contradicting the certificate of origin | Keep place of manufacture consistent; port of loading goes in the port-of-loading field |
| 7 | Issue date after the shipment date | Issue documents before dispatch, or the entry gets flagged as made after the fact |

None of these are errors of knowledge. They are errors of assembly — seven documents produced by three people in two systems, reconciled by nobody.

**The fix is not more care, it is a single source of truth**: one master data sheet per shipment, from which every document is generated, so a field can only exist once. If a field exists twice, it will eventually disagree with itself.

## Related

- Spec sheets, catalogs, quotations and shipment paperwork that has to agree with them — sample sets in English, Spanish, Portuguese, German, French and Arabic: <https://delivery-studio-site.pages.dev/en/>
- Field notes: <https://delivery-studio-site.pages.dev/en/blog/>
