## Upgrading Functionality ##
### Initial Thoughts, Attempts, and Issues ### <--new page-->
#### Ideas ####
- My data is centered around players, so I wanted to create a front-end interface that would function like a search engine
- Needed method to connect database to some sort of site or server
- My initial attempt at this followed a tutorial the professor had shared from a another student, involving uploaded the database into an instance running on AWS
- After following the steps, I wasn't really sure what to do next. I started looking for other methods
#### Flask ####
- Came across Flask, a python-based web framework that seemed perfect for small scale projects
- As I had never used Flask before, I searched up for some introductions/tutorials, primarily following the one found [here](https://www.digitalocean.com/community/tutorial-series/how-to-create-web-sites-with-flask), on DigitalOcean.com
- Ran into another issue right at the beginning of learning Flask—I had no background in HTML. I was able to find decent tutorial/information on DigitalOcean [here](https://www.digitalocean.com/community/tutorial-series/how-to-build-a-website-with-html), with the basics being fairly straight forward
- After learning the HTML bits, I worked through Flask, and once I felt semi-comfortable I began working on what would be my project
- Also should mention I am working with Jinja2, which was included in the tutorial to interact with Flask efficiently 
### Building the Website  ### <--new page-->
#### Connecting the Database ####
- I needed a way to connect my database to my Flask app
- MySQL has it's own module for this, [MySQL Connector](https://www.mysql.com/products/connector/)
- I followed the documentation provided, it was fairly straight forward as I was only querying the database
- Successfully connected to my database
#### Website Framework ####
- For the framework of my website, I used what I had done in the tutorial I had initially followed for HTML
- Used basic bootstrap framework for website outline, [sourced from bootstrap](https://getbootstrap.com/docs/4.3/getting-started/download/)
- Outlined some ideas for different pages:
  - Needed a general player search engine page
  - Wanted a data analysis page
  - Wanted a page about teams and team payrolls
#### Creating the Search Engine #### <--new page-->
- Roadblocks:
  - Multiple players with same name, can't just link directly from full name to stats page
  - Some names are difficult to write out in full
  - User experience: faster and easier if they can just type "Lebron" or "Kareem"
- Decided I would design it as so:
  - User searches for player
  - Matches are returned
  - Player selects player he wants
- Problem now was how do I actually implement this?
  - Actual query was very simple
  - Struggled a bit with how requests would be handled. Do I send to a new page or not? How do I process input?
- Solution:
  - Have search method with an optional parameter:
```python
    @app.route('/playerinfo/<id>/')
    def pinfo(id):
        stats = query_playerdata(id)
        salaries = query_playersalaries(id)
        totalsal = query_totalsalaries(id)
        return render_template('playerinfo.html', pstats=stats, psals = salaries, ptotal = totalsal)
```
  - Default page has search bar that sends the result back to the same page:
```html
    <form action="/playersearch/" method="post">
        <input type="text" name="player_name" size="30"
        placeholder="Enter a name""></input>
        <input type="submit"
        value="Search">
    </form>
```
  - Which is then queried by outer functions in app.py and returned to pinfo
  - Used a sanitizing function to remove special characters from input and prep it for the query
  - Query used the "LIKE" function and a string concatenation 
  - Now, playersearch.html can display the results. Added the year they were drafted to differentiate results.
```html
    {% if players!="" %}
    <h5 style="margin-top: 10px; margin-bottom: 5px;">Player, Draft year</h5>
    {%endif%}
    {% for player in players %}
        <a href="{{ url_for('pinfo', id = player[2]) }}">{{ player[0] }}, {{ player[1] }}</a>
        <br>
    {% endfor %}
    {% endblock%}
```
#### Creating the Player Profile #### <--new page-->
#### Player Profile: Stats ####
- This step was fairly straight forward, but still was incredibly time consuming
- Started with gathering stats
  - Broke down the queries into groups by relation
  - Ended up with six groups, which were each queried then added into a table to be return and accessed:  
    <img width="1174" alt="Screenshot 2023-08-27 at 1 42 09 PM" src="https://github.com/chakrupka/Project61/assets/107597448/0ab07939-f921-4646-9ebf-2966ebd1ce43">
  - This helped avoid one gargantuan messy query and then also simplified the access of data
- Added each group to drop-down tables on their profile
- Wanted more pop and ambitious, what if I could load a picture for the player?
  - Check BBRef website source code, find out that each player profile has the same link, just with their unique playerid:  
  `https://www.basketball-reference.com/req/202106291/images/headshots/(id).jpg`
-   Thus was able to load by replacing with the id variable of the player
- Messed around with formatting for a while to make it all look good
#### Player Profile: Salary ####
- Initially, the stats were going to be their own page. 
- Messed around with search engine, added two links next to names one for stats one for salary
- Also ordered search results by draft year
- Finally decided for simplicity and design purposes, to just have stats and salary on same page
- Added return salary variables to pinfo function, created new salary query function
- Query straightforward, but displaying was a bit tricky
- Decided to use jinja forloop and place results into a table like so:
```html
<table class="table" style="max-width:425px;">
    <tr>
        <th>Season</th>
        <th>Team</th>
        <th>Salary</th>
    </tr>
    {% for year in psals %}
        <tr>
            <td>{{ year[0] }}</td>
            <td>{{ year[1] }}</td>
            <td>{{ year[2] }}</td>
        </tr>
    {% endfor %}
    <tr>
        <td>TOTAL</td>
        <td></td>
        <td>{{ptotal[0]}}</td>
    </tr>
</table>
```
  - Also added a query that totaled their career salary (ptotal) at the end
- Thus, the search engine and results page were just about done. This is what the final result looks like:
![ezgif com-video-to-gif](https://github.com/chakrupka/Project61/assets/107597448/a798df62-f099-4947-a5ce-b4f634bce0dc)

