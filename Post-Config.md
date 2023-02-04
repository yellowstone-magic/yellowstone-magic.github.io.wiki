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
the name you wish to be credited by

### thumbnail
the value must be the filename and filetype such as `ex-thumbnail.png` or `ex-thumbnail.webp`

the template will first search within the assets folder matching the date stamp of your post when locating the thumbnail.  so for example - if your post was date stamped for `February 1st, 2023` - then that means your thumbnail should be placed into the folder `/assets/2023-02-01/`

if unable to find a thumbnail matching the value there, it will then attempt looking in /assets/theme/

typically speaking, if you need a post-specific thumbnail it should go in the date folder.
if you want a custom thumbnail to use for all of your posts, but different from the default image for the category you are posting in, the image should go in /assets/theme/

try to give the thumbnail a descriptive name, like an abbreviated post title, or your custom category name, rather than something vague like 'thumbnail' or 'post-image'

the thumbnail field may be omitted in favor of using the category default image