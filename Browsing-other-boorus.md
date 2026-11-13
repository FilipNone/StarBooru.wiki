The *Boorus* tab is a browser for other sites: Danbooru, Gelbooru and its forks (Safebooru, Rule34 and others), Moebooru sites (yande.re, Konachan), e621 and e926, and Blombooru. Your server asks the sites for you, so they see your server and never your device. It needs URL import to be on, which it is unless your admin turned it off.

## Searching

Turn sites on and off with the chips at the top, then type in the search box. It completes tags from the first site that is on, with how many posts each tag has. An empty search shows each site's newest posts.

Most tags are spelled the same everywhere. Ratings and sorting are not, so StarBooru translates these for each site:

| You write | What it means |
|---|---|
| `rating:safe`, `rating:sensitive`, `rating:questionable`, `rating:explicit` | That rating, in each site's own letters or words. Sites with three ratings have no "sensitive"; there it becomes questionable. |
| `order:score` | The best scored first. |

Anything else goes to every site as you typed it, including a site's own short forms such as `rating:s`.

With several sites on, their results are mixed in the order of the chips. *Hide duplicates* drops a post when the same file already came from another site, and the post you keep says where else it is.

The star keeps the search and its sites. Kept searches show as chips when the search box is empty.

## Saving posts

Open a post to see it large, with its tags by category, its rating, size, score, date and source. *Save* imports the original with the site's tags, rating and source. Your server downloads it in the background, so you can keep browsing or close the app.

To save many at once, turn on selection, pick the posts, add tags for all of them if you like, and press *Save*.

A post you already saved is marked, and opens your copy.

## Accounts

Some sites show more with an account, or allow longer searches: Danbooru takes two tags in a search without one. Gelbooru's API answers only with one. Without it StarBooru reads Gelbooru's own pages, which works but gives fewer details until you open a post.

*Sites* takes a login (a user ID on Gelbooru) and an API key for each site. You find them in your account settings on that site. The key is encrypted on your server and is never sent back to an app; it only goes to its site. If your admin changes `STARBOORU_SECRET`, saved accounts have to be entered again.

*Sites* is also where you add a site that isn't in the list: its address and which kind of site it is.

## Limits

Every site limits how fast it may be asked. Your server keeps to those limits for everyone who uses it, so a search can take a moment longer when several are going. When a site says it is busy, StarBooru leaves it alone for as long as the site asks, and imports from it wait and try again by themselves. When a site refuses a search, you see what the site said.
