# what else

live at https://whatelse.ritendn.com

a small page that shows what else the price of a new phone (or any big purchase in india) could be. it is made by [@ritendn](https://ritendn.com).

it's plain html. there is nothing to build or install. a push to `main` updates the live site.

## change things

everything is in `site/index.html`, inside the script at the bottom:

- `PRODUCTS`: the phones and other things at the top, with their prices
- `ITEMS`: the picture cards, their notes and prices
- `MIXES`: the ready mixes
- `SRC`: where the prices come from. update the date there when you recheck them

each card uses the picture with the same id, next to it in `site`.

pictures were made with magnific.
