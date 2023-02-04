a brief explanation of the different config options for a post

## firstly, here is an example config:

`---`

`layout: post`

`title:  "Example Post"`

`date:  2023-02-01 00:00:00 +0000`

`category: Example Post`

`author: TestAuthor`

`thumbnail: example-post.webp`

`---`

the config for a post is a series of `key: value` pairs between triple dashes, at the top of your post markdown file

## briefly in order:

### layout
this should essentially always be 'post' as it tells the system what template to load your markdown content into

### title
human readable title for your post, which will appear along with the other post meta, and as the link in the posts index

### date
a timestamp for when you would like the post to be considered published on, uses the format YYYY-MM-DD HH:MM:SS +TIMEZONE

### category
can be multiple words or just one, does not have to be an existing category in order to work, you can just make one up on the spot if needed.
however, it would be best to see if your post would fit under one of the existing categories before adding another just for clarity.

### author
the name you wish to be credited by

### thumbnail
the value must be the filename and filetype such as test-thumbnail.png or test-thumbnail.webp

the template will search within the assets folder matching the date stamp of your post when locating the thumbnail
so for example, if your post was date stamped for February 1st, 2023, your thumbnail should be placed in the folder /assets/2023-02-01/

try to give the thumbnail a descriptive name, like an abbreviated post title, or your custom category name, rather than something vague like 'thumbnail' or 'post-image'