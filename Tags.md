Tags are how you find anything in StarBooru. A tag has no spaces (`blue_sky`), is lower-case, and is cleaned up for you as you type.

## Adding tags

In the viewer, press `E` or choose *Edit* next to *Tags*. Suggestions appear as you type, and if you type a tag that doesn't exist, *did you mean* chips offer the closest ones.

To change many posts at once, turn on selection in the gallery, and hold Shift while clicking to select a range. You can then add or remove tags, set a rating or delete.

## Categories

The viewer groups a post's tags and colours them by category: Artist, Copyright, Character, general sections such as Hair or Clothing, Other and Meta.

Set a category with a prefix when tagging, or on the tag's page:

```text
artist:some_name  character:some_name  copyright:some_name  meta:some_name
```

## The tag tree

Tags can have parents, such as `clothing › footwear › boots`. Searching `footwear` then finds `boots` too, and `-footwear` excludes the whole branch. New servers start with a Danbooru-style set of tags under ten sections: people, hair, eyes, skin, body, expression, pose, clothing, setting and style.

To change a tag, open the **Tags** tab and pick it. Its page holds its category, its place in the tree, its aliases and what it implies.

## Aliases and implications

- **Alias:** a second name for a tag. `blond_hair` finds `blonde_hair`, and adding an alias merges any tag that already has that name. About forty common spellings are aliases from the start.
- **Implication:** one tag brings another along. If `boots` implies `footwear`, every post with `boots` gets `footwear` too, including older posts.

## People in a picture

With a plain tag list, a search for `blonde_hair boots` also finds a picture where one person is blonde and someone else wears the boots. The *People* card in the viewer solves that: add each person in the picture, with a kind (girl, boy, other), an optional name, their clothing and their traits.

You can then search one person at a time:

```text
{girl blonde_hair boots}
```

Counts such as `1girl`, `2girls`, `multiple_girls` and `solo` follow the people you add. A person can also be marked as cosplaying a character, which adds `name_(cosplay)` and `cosplay`.

## Automatic tags

Each new post gets tags from the file itself, such as `lowres`, `highres`, `hd`, `4k`, `horizontal_image`, `animated`, `video` and `sound`. This happens once per post, so a tag you remove stays removed. An admin can turn it off in *Administration › Server*.

The file's date is read from it too, when it has one. For suggestions based on what a picture shows, see [AI features](AI-features).
