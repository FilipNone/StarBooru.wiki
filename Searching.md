![Search with tag autocomplete](https://raw.githubusercontent.com/FilipNone/StarBooru/main/docs/showcase/search-dark.webp)

Type terms separated by spaces, and a post has to match all of them. A query holds up to 40 terms. Inside the app, *Settings › Help and legal* has a cheat sheet with a box that explains any query as you type it.

```text
blue_sky -cloud rating:safe order:score
```

This finds posts with `blue_sky`, without `cloud`, rated safe, best first.

## Tags

| Term | Finds |
|---|---|
| `blue_sky` | Posts with this tag, or a tag under it in the tree, so `footwear` also finds `boots` |
| `-cloud` | Posts without this tag or any tag under it |
| `artist:some_name` | The tag `some_name`. In a search, the prefix is ignored. |
| `{girl blonde_hair boots}` | Posts where one person has all of these. `girl`, `boy` or `other` also says who. |
| `-{boy hat}` | Posts where no one does |

Spaces separate terms, so `blue sky` means two tags: write `blue_sky`. Tags are lower-cased, and an alias finds its tag. See [Tags](Tags).

If a tag doesn't exist, the search uses the closest one in use and a banner says what changed. Add `exact:true` to search exactly what you typed.

## Filters

| Term | Finds |
|---|---|
| `rating:safe` | That rating: `safe`, `s` sensitive, `q` questionable, `e` explicit. `g` and `general` also mean safe |
| `rating:safe rating:q` | Any of the listed ratings |
| `-rating:e` | Any rating but this one |
| `type:image`, `type:animation`, `type:video` | That kind of media |
| `status:deleted` | Posts in the recycle bin |

## Date

A post's date is the one in the file, or the upload date if the file has none.

| Term | Finds |
|---|---|
| `date:2024`, `date:2024-03`, `date:2024-03-15` | Within that period |
| `date:2023..2024`, `date:2023-06..`, `date:..2024` | A range, with either end open |
| `date:>2023-06`, `date:<=2024` | After or before a period |
| `date:>30d` | More than 30 days old |
| `date:<7d` | Less than 7 days old |

Ages can use `h`, `d`, `w`, `mo` and `y`.

## Size

| Term | Finds |
|---|---|
| `width:1920`, `height:>1080`, `width:1000..2000` | A size in pixels: exact, compared or in a range |
| `mpixels:>8`, `mpixels:2..4` | Megapixels. A bare `mpixels:8` means about 8. |
| `ratio:16:9`, `ratio:1.78`, `ratio:>1` | Width over height. `ratio:1` is square, and `ratio:>1` is wider than tall. |

The server also adds meta tags by itself, such as `lowres`, `highres`, `absurdres`, `hd`, `full_hd`, `4k`, `8k`, `horizontal_image`, `animated`, `video` and `sound`. They search like any other tag.

## Colour

| Term | Finds |
|---|---|
| `color:red` | That colour, or the nearest one stored. The names are `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`, `brown`, `black`, `gray` and `white`. |
| `color:2060e0`, `color:#2060e0`, `color:26e` | Any colour, in hex |
| `-color:red` | Pictures without this colour |

The gallery also has a colour picker, with a wheel, a box for a hex value and named swatches, and a post's colours in the viewer are swatches you can search with.

## Text in images

This works when [text reading](AI-features#text-in-images) is on.

| Term | Finds |
|---|---|
| `text:hello` | The text read in the image has this word, in any case |
| `text:"no parking"` | It has all these words |
| `-text:sale` | It doesn't have this word |

## Sorting

Add one `order:` term, or use the menu in the gallery. `sort:` works the same way.

| Term | Sorts by |
|---|---|
| `order:newest` | Newest first, the default |
| `order:oldest` | Oldest first |
| `order:score` | Highest score |
| `order:size` | Largest file |
| `order:pixels` | Highest resolution |
| `order:longside` | Longest side |
| `order:tags` | Most tags |
| `order:updated` | Most recently edited |
| `order:random` | A new shuffle every time |

Add `_asc` or `_desc` to set the direction, as in `order:size_asc` for the smallest files first.

## Saved searches

Star a search in the gallery header to keep it, and tap the star again to forget it. Saved searches appear as chips above the unfiltered gallery. Each account has its own, up to 200.
