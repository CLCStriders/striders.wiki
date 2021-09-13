Content is split into two types, posts and pages.

Posts are news items, these are timely and are displayed in reverse chronological order. i.e users see the most recent item first and can navigate through the history. This is commonly known as a 'blog' format. The key benefit is the more recent item is probably the most relevant.

Pages are generally static in terms of content as they don't tend to change very often. There is only one published version of the page like 'about', 'training', and 'membership'.

## Creating Posts
To create a post, add a file to your _posts directory with the following format:

`YEAR-MONTH-DAY-title.md`
Where YEAR is a four-digit number, MONTH and DAY are both two-digit numbers, md is the file extension representing the format used in the file. The following is an example of a valid post filename:
`2012-09-12-how-to-write-a-blog.md`

All blog post files must begin with front matter which is typically used to set a layout or other meta data. For a simple example this can just be empty:

    ---
    layout: post
    title:  "Welcome to the website!"
    Categories: road results
    ---

underneath the front matter, you include your contents normal

### Including an image asset in a post:
    ![My helpful screenshot](/assets/screenshot.jpg)`

### Linking to a file
    ... you can [get the PDF](/assets/mydoc.pdf) directly.`