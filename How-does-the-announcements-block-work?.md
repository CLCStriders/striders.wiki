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

I use markdownify to process the content, jsonify to make it JavaScript safe and then append a comma to make my array.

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

**collection content item (test.md)**
Put this file in `_announcements` folder in the root. notice the underscore. The name of the folder needs to match the collection specified in the config.yml
    ---    
    published: true
    ---
    
    This is a test post