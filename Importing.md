*Settings › Import from another booru* moves a whole library into StarBooru. The server does the work in the background and carries on after a restart. A file you already have merges into its post, so importing twice is safe.

The other site has to be running, and the StarBooru server has to be able to reach it.

## What comes across

Every post with its tags, rating, source, date and your likes, plus aliases, implications, and pools or albums as tags.

**What stays behind everywhere:** comments, other users and their accounts, notes on images, titles and descriptions, site-wide scores and the order inside pools.

## What each site needs

| From | What it needs |
|---|---|
| szurubooru | User name and a login token, or you get what guests can see. YouTube posts are skipped. |
| Shimmie2 | The Ouroboros API extension turned on, and an API key if guests can't see everything. Pools and aliases of several words can't come across. |
| Danbooru | User name and API key, or you get what guests can see and no favourites. Only favourites become likes. |
| Stash | The API key, if it has one. Stash has no safety ratings, so every post gets the rating you choose. |
| Blombooru | An admin's API key for aliases and implications. |
| Monbooru | A token with read access, if the site uses them. Every gallery comes across. Aliases can't. |
| LANBooru | Nothing. It has no aliases, implications or albums. |

## Who can import what

An admin can import from the server's own network, and brings aliases and implications too. Anyone else reaches what the server's URL import setting allows, and brings posts only.

## If something fails

The import lists what failed. Files over the upload limit or in a format StarBooru refuses end up there. Raise the limit if that's the cause, then press *Import again*.

If the site is on your home network and you aren't an admin, the import can't reach it until an admin sets `STARBOORU_URL_IMPORT=private`. That setting also lets anyone with an account make the server fetch from your network.

## A few posts instead of a library

To pick individual posts from a site, use the *Boorus* tab. See [Browsing other boorus](Browsing-other-boorus).
