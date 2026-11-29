# Car Rental Quote Audit

A small offline worksheet for checking whether a rental quote's displayed total matches the line items shown beside it, and for comparing two quotes in the same currency.

It does not find coupon codes, predict a provider's rules, or guarantee that a reservation will keep the same price. Enter the figures shown in your own quote and terms.

## Use the browser tool

1. Open [quote-audit.html](quote-audit.html), choose **Raw**, and save the file to your device.
2. Open the saved file in a current browser. The page runs locally and makes no network requests or browser storage writes.
3. Enter the currency and the line items shown at the same booking step for each quote.
4. Compare the calculated line-item total with the displayed total. A difference is a prompt to re-check the quote, not proof that the provider made an error.
5. Keep a copy of the quote and its terms if you need to revisit the comparison.

The arithmetic is **base rate − listed discount + listed taxes and mandatory fees + selected extras**. Enter zero for a line item that the quote does not show; the browser form requires an explicit value so a missing figure is not silently treated as zero. Do not compare unlike stages (for example, one quote's amount due now with another quote's pickup balance), and do not compare different currencies. No currency conversion is performed.

A blank record sheet is available in [quote-comparison-template.csv](quote-comparison-template.csv). It has no sample prices or codes.

For source-backed rental-provider pages and booking checks, see [Rental Promo Radar](https://rentaldealradar.com/).