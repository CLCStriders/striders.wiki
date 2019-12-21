    `# open / full /closed
    State: full
    ---
     {% if page.state == open %}
	<div class="alert alert-success" role="alert">
	<a href="{{ page.signUpUrl }}">The {{ page.signUpYear }} Staverton 10 Race Entries are open, spaces are limited so sign up now!</a>
	</div>
    {% endif %}
    {% if page.state == full %}
	<div class="alert alert-warning" role="alert">
	Unfortunately places in the {{ page.signUpYear }} Staverton 10 have sold out!</a>
	</div>
    {% endif %}
    {% if page.state == closed %}
	<div class="alert alert-danger" role="alert">
	Entries for the {{ page.signUpYear }} Staverton 10 are currently closed.
	</div>
    {% endif %}`

In the front matter (above the `---`) you can see a `state` key with an entry `full` by changing this flag the if statements become true or false and display is altered to let users know whether entries are open, full or closed.

Other front matter items include the `year` reference and the `url` to the sign up form (currently entry central) These need to updated once a year.