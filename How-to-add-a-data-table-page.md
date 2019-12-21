Adding a new page to display a data table (sourced by a csv file) needs the following javascript adding to the footer `tablename` needs replacing with the actual table name you want to use - this needs to be unique
`filename` is the name of the csv file i.e `filename.csv` and needs to be replaced below.
you then need to fill in the columns information, you can add as many columns as you like, but the fewer the better otherwise it doesn't display well on mobile devices etc.

    // tablename
    var tablenameData =  {{ site.data.filename | jsonify }} ;
    var tablenameTable = $("#site_data_filename ").DataTable({
        "paging": false,
        "info": true,
        "columns": [
            { data: "Date" },
            { data: "Race" },
        ]
    });
    tablenameTable .rows.add( tablenameData ).draw();

Once that is complete you need to create you `pagename.md` file in the `pages` folder. Notice the `pagename` title this gets displayed as the heading on the page, the `table` `id` has the `filename` in it too. and lastly the `th` tags in the html are for column headings and these need to match the ones above. Note the need to include the `data-field` value as well as the label (between the `>` and `</th>` parts (this gets displayed on the page to the user.

    ---
    title: pagename
    layout: default
    ---
    some content
   <table id="site_data_filename">
    <thead>
        <tr>
          <th data-field="Date">Date</th>
          <th data-field="Race">Race</th>
        </tr>
    </thead>
    </table>

Notes: the CSV file gets converted to JSON and it must be valid JSON so check this first - see this wiki for how: [[Advanced Development Tools]](https://github.com/ChelseaStats/striders/wiki/Advanced-Development-Tools)

that is it.