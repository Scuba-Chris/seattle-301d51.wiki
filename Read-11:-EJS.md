* The set up is about like the standard express server that we setup in class.

* using the ejs function you can pass values through the HTML. Loops and if else statements can also be used.

* ejs partials can be used to easily pass nav bars and footers from page to page on a site.
<%..... file name ...... %>;

* to use a single variable you use the syntax
<%= tagline %>

### Looping Over Data

<!-- views/pages/index.ejs -->

<h2>Loop</h2>

<ul>
    <% drinks.forEach(function(drink) { %>
        <li><%= drink.name %> - <%= drink.drunkness %></li>
    <% }); %>
</ul>

* EJS lets build applications quickly, when we don't need anything too complex. By using partials and having the ability to easily pass variables to our views, we can build some great applications quickly.


