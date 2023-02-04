a brief explanation of the different config options for a post

## example post config:

```
---
layout: post
title:  Example Post
date:  2023-02-01 00:00:00 +0000
category: Example Post
author: ExAuthor
thumbnail: example-post.webp
---
```

the config for a post is a series of `key: value` pairs between triple dashes, at the top of your post markdown file

**of all of these attributes, only thumbnail is optional.**  the rest are all required, and marked below with an asterisk (*) for emphasis

## explanation of attributes:

### layout* 
this should essentially always be `post` as it tells the system what template to load your markdown content into

### title*
human readable title for your post, which will appear along with the other post meta, and as the link in the posts index
does not have to be written `"within quotation marks"` as a string, but it is permitted to do so

### date*
a timestamp for when you would like the post to be considered published on, uses the format `YYYY-MM-DD HH:MM:SS +OFFSET`
+OFFSET refers to the UTC offset of your timezone

### category*
can be multiple words or just one, does not have to be an existing category in order to work, you can just make one up on the spot if needed.
however, it would be best to see if your post would fit under one of the existing categories before adding another just for clarity.

### author*
the name or names to be credited by on the post

### thumbnail
the value must be the filename and filetype such as `ex-thumbnail.png` or `ex-thumbnail.webp`.

the file folder where the thumbnail is located is not necessary.

try to give the thumbnail file a descriptive name, like an abbreviated post title, or your custom category name, rather than something vague like 'thumbnail' or 'post-image'


if you want a post-specific thumbnail for a single post, the thumbnail image should go in the folder `/assets/YYYY-MM-DD/` matching the posted date, along with any other images used in the body of the post.  if the folder does not exist yet, you can create it.


if you want a thumbnail for a series of posts, distinct from the default thumbnail the post category - but shared among the series of posts, the thumbnail image should be placed in `/assets/theme/` so that it only needs to be uploaded once.  a good example of this is `night-shift.webp` used for night shift report posts under the game reporting category.


if the default category thumbnail will suffice, the thumbnail field may be omitted

