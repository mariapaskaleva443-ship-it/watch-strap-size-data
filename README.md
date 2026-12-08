# Watch strap size data

Open reference data on strap widths and fittings for luxury watch models, maintained by [Luxury Watch Straps](https://luxury-watchstrap.com).

**Quick answer:** most luxury watches take a 20, 22 or 24mm strap. Watches with integrated or proprietary fittings (Patek Philippe Nautilus, Audemars Piguet Royal Oak, Hublot, Richard Mille, Vacheron Constantin Overseas, Tissot PRX) use two-number sizes such as `25x13`, meaning width at the case x width at the buckle or clasp.

_Updated: December 2026_

## Files

| File | What it contains |
|---|---|
| [`strap-sizes.csv`](strap-sizes.csv) | One row per brand and model family: reference or case size, strap size in mm, fitting type, and a link to the matching strap collection |

## Columns in strap-sizes.csv

| Column | Meaning |
|---|---|
| `brand` | Watch brand |
| `model` | Model family or families sharing the same size |
| `reference_or_case` | Reference numbers or case diameter when the size depends on them |
| `strap_size_mm` | Single number = lug width. `AxB` = width at the case x width at the buckle |
| `fitting` | `lug width` (standard spring bars), `integrated`, `proprietary` or `interchangeable` |
| `collection_url` | Straps made for that brand |

## How to use it

1. Find your brand and model. If several rows match, use the reference number on the case back.
2. For a single number, measure between the inner faces of the lugs with calipers to confirm.
3. For an `AxB` size, buy a strap made for that exact reference: a flat strap of the same width will not fit the case.

More detail: [how to measure lug width](https://luxury-watchstrap.com/what-is-watch-lug-width-and-how-to-measure-it/) and the [strap size guide by brand](https://sites.google.com/view/luxury-watchstrap).

## Notes

- Sizes come from the straps we make and fit; manufacturers can change dimensions between generations, so check the reference.
- Corrections are welcome: open an issue with the model, reference and measured size.
- Brand and model names are used only to describe compatibility. Luxury Watch Straps sells aftermarket straps and is not affiliated with or endorsed by the watch brands listed.
