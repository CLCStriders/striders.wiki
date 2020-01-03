Without using a plugin (which might be a requirement if you are using github pages for example and don't want the choice to be set only at build/rebuild time.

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

**Add flag to page**

    ---
    layout: home
    title: 
    slider: true
    announcements: true    
    ---

**collection content item (test.md)**

    ---    
    published: true
    ---
    
    This is a test post