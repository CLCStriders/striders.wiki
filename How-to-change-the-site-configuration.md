The following settings are in the <a href="https://github.com/ChelseaStats/striders/blob/master/_config.yml">_config.yml</a> file and are `key: value` pairs and must be treated as text.

Each attribute can be used on the site by using the key `site.cache` for example this will then render the output value. To use these type `{{ site.cache }}' on the page where you want it to be used.

* `highlighter:    rouge`
This is used in the online editor, and should not change

* `permalink:      ./:title`
This is the permanent link to a page or post (i.e taking whatever is given in the title of the file)

* `name:           CLC Striders`
This is a name that forms part of the information given to browsers and search engines

* `description:    "Cheltenham Running Club"`
This is the description that forms part of the information given to browsers and search engines

* `slogan:         "CLC Striders Running Club"`
This is the slogan (that gets used in the main menu on each page

* `author:         CLC Strider`
A default author (that appears in the RSS feed and tells readers who created the item

* `url:            https://striders.thechels.uk`
The url used to render the website

* `cache:          hbjhvkkkkugcjykvckfjkgvhlcufk`
A cache attribute that gets appended to assets like css, javascript and csv data loaded. this enable the webmaster to break the cache and load a fresh copy of files.

* `themeColor:     3e9b00`
Some mobile phones support this colour.

* `copyright:      "CLC Striders"`
The copyright text in the footer

The following are a bunch of social sites and their addresses

* `twitter:        https://twitter.com/CLCStriders`
* `facebook:       https://www.facebook.com/CLCStriders/`
* `strava:         https://www.strava.com/clubs/clc-striders`
* `instagram:      https://instagram.com/CLCStriders`

The following are a bunch of important code settings that'll never change

* `encoding:       UTF-8`
* `future:         true`
* `exclude:        ["README"]`
* `sass:`
*   `style:        compressed`
* `gems:`
*   `- jekyll-feed`