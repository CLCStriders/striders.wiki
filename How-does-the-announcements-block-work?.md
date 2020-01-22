_did you mean [How to add/remove an announcement?](https://github.com/ChelseaStats/striders/wiki/How-to-add-remove-an-announcement%3F)_

This uses collections as it's data source and some feature flags set in the page front matter.

    {% if page.announcements %}
        <script>
            // homepage callout
            var taglines=[ 
             {% for txt in site.announcements %} 
               {{ txt.content | markdownify | jsonify | append: "," }}
            {% endfor %}
            ]
            var selection = document.querySelector('#tagline') !== null;
            if(selection) {
                document.querySelector('#tagline').innerHTML = taglines[ Math.floor(Math.random()*taglines.length) ];
            }
         </script>
    {% endif %}

We then use markdownify to process the content, then jsonify to make it JavaScript safe and then append a comma to make an array.

The Javascript then populates one randomly at page load.

**Add collection to config.yml**

    collections:
       announcements:

**Add flag to page (index.md for the homepage)**

    ---
    layout: home
    title: 
    slider: true
    announcements: true    
    ---

If announcements is set to `false` then the entire block will disappear from the homepage.

If set to true, but all collection items (see below) are set to published `false` then a default welcome message will be displayed.

This default message can be changed in the config.yml file

**collection content item (test.md)**
Put this file in `_announcements` folder in the root. notice the underscore. The name of the folder needs to match the collection specified in the config.yml


    ---    
    published: true
    --- 
    This is a test post