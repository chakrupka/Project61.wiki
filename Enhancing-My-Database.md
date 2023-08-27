# Upgrading Functionality #

***

## Initial Thoughts, Attempts, and Issues ##
### Ideas ###
- My data is centered around players, so I wanted to create a front-end interface that would function like a search engine
- Needed method to connect database to some sort of site or server
- My initial attempt at this followed a tutorial the professor had shared from a another student, involving uploaded the database into an instance running on AWS
- After following the steps, I wasn't really sure what to do next. I started looking for other methods
### Flask ###
- Came across Flask, a python-based web framework that seemed perfect for small scale projects
- As I had never used Flask before, I searched up for some introductions/tutorials, primarily following the one found [here](https://www.digitalocean.com/community/tutorial-series/how-to-create-web-sites-with-flask), on DigitalOcean.com
- Ran into another issue right at the beginning of learning Flask—I had no background in HTML. I was able to find decent tutorial/information on DigitalOcean [here](https://www.digitalocean.com/community/tutorial-series/how-to-build-a-website-with-html), with the basics being fairly straight forward
- After learning the HTML bits, I worked through Flask, and once I felt semi-comfortable I began working on what would be my project
- Also should mention I am working with Jinja2, which was included in the DigitalOcean tutorial to interact with Flask efficiently

***

## Building the Website  ##
### Connecting the Database ###
- I needed a way to connect my database to my Flask app
- MySQL has it's own module for this, [MySQL Connector](https://www.mysql.com/products/connector/)
- I followed the documentation provided, it was fairly straight forward as I was only querying the database
- Successfully connected to my database
### Website Framework ###
- For the framework of my website, I used what I had done in the tutorial I had initially followed for HTML
- Used basic bootstrap framework for website outline, [sourced from bootstrap](https://getbootstrap.com/docs/4.3/getting-started/download/)
- Outlined some ideas for different pages:
  - Needed a general player search engine page
  - Wanted a data analysis page
  - Wanted a page about teams and team payrolls

***

## Creating the Search Engine ##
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
  - Have a page (playersearch.html) that has search bar, sends the search to psearch function: 
  ```html
    <form action="/playersearch/" method="post">
        <input type="text" name="player_name" size="30"
        placeholder="Enter a name""></input>
        <input type="submit"
        value="Search">
    </form>
  ```
    - psearch handles search, if query is submitted, return results back to playersearch.html with matched names:
  ```python
    @app.route('/playersearch/', methods=['GET', 'POST'])
    def psearch():
        players = ""
        if request.method == 'POST':
            req = request.form.get('player_name')
            if req != "" and not bool(re.match('^[^a-zA-Z0-9]*$', req)):
                players = query_playername(req)
        return render_template('playersearch.html', players = players)
  ```
    - Two safeguards for input:
      - psearch checks to make sure the search was valid (contains characters) and makes sure it isn't only special characters
      - Outer sanitizer function then preps the input for the query, removing any special characters and formatting it correctly to maximize results with the LIKE function:  
        ```python
        def sanitizer(in_str):
            interim_str = in_str.replace(" ", "%").replace("-", "%")
            sanitized_str = re.sub(r'[^a-zA-Z0-9%]', '', interim_str)
            return sanitized_str
        ```
    - query_playername uses the "LIKE" function with a parameterized input and another string concatenation to match broadly
    - Now, playersearch.html can display the results. Also added the year they were drafted to differentiate results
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
    - Results/names are links using the url_for method to send a parameter (playerid) to result (pinfo) function
    - pinfo handles gathering player data
  ```python
    @app.route('/playerinfo/<id>/')
    def pinfo(id):
        stats = query_playerdata(id)
        salaries = query_playersalaries(id)
        totalsal = query_totalsalaries(id)
        return render_template('playerinfo.html', pstats=stats, psals = salaries, ptotal = totalsal)
  ```

***

## Creating the Player Profile ##
### Player Profile: Stats ###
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
### Player Profile: Salary ###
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

***

## Team Information ##
### Initial thoughts ###
- Wanted something related to the teams in the nba
- Decided on doing a roster for each team, with payrolls for the last available season
### Implementation ###
- My data includes teams that are no longer in existence due to moving or rebranding
- Need to only get current teams
  - Solve this with a manual search with a NOT IN function, with a list of teamids that I want to exclude
- Don't want to manually go through all thirty teams and display their results
- Solution:
  - Create a teams page with a list of all thirty teams
  - Each team has a link to its team page
  - Achieved this through a function with an optional parameter for the team id
  - Team id is then processed in a teaminfo function which searches for all players that got paid by that team in the 2017-18 season
 ### Team Info ###
- Player info is then processed and formatted into a table
- Small issue: I wanted the salary to be formatted with comma delimeters (like 1,000 instead of 1000) but _also_ be sorted. MySQL sorts formatted numbers by the first digit and so on, so 900,000 comes before 10,000,000 for example.
  - Solution: have the Query return two columns, one formatted and one not
  - Returned table is sorted by the non-formatted column
  - But only formatted data is used when displayed on the site
```MySQL
SELECT p.id, p.name, SUM(s.salary) AS sal_unformatted, FORMAT(SUM(s.salary), 0) AS sal_formatted 
FROM salaries s JOIN players p ON p.id = s.id 
WHERE s.season = "2017-18" AND s.team_id = input 
GROUP BY p.id, p.name 
ORDER BY sal_unformatted DESC;
```
- I also made it so that each player on the payroll would have a link to their own player profile
- Final result:  
![ezgif com-video-to-gif (1)](https://github.com/chakrupka/Project61/assets/107597448/87c5d517-7f10-4557-be3c-d13d3d8cb8ab)

***

## Data Analysis ##
### Questions ###
- Wanted to have some sample data analysis on the website itself
- Thought of some sample questions based off my initial ideas
- Related to colleges, earnings, height
### Answers ###
- This page was relatively straightforward, especially because I was much more comfortable working with the whole environment at this point
- Put questions into dropdown tables
- Process was simply just querying info then displaying in a nice manner
- Decided to add a bit extra to the average salary question 
  - Colored the percent change YoY column based on whether it was an increase or a decrease
- Final result:  
![ezgif com-video-to-gif (2)](https://github.com/chakrupka/Project61/assets/107597448/c3f55c67-153e-486c-9bc4-7ca3cea7c63a)

***

## Final steps ##
### Error Testing ###
- Created an error catching function that displays a more polished page simply telling the user something has gone wrong, and offering a link to take them home
- Made sure all aspects of site were working properly
### Polishing Website ###
- Created homepage with links to website and github
- Created about page
- Added all links to navbar

***

## References ##
https://www.digitalocean.com/community/tutorial-series/how-to-create-web-sites-with-flask  
https://www.digitalocean.com/community/tutorial-series/how-to-build-a-website-with-html  
https://www.digitalocean.com/community/tutorials/how-to-use-string-formatters-in-python-3  
https://getbootstrap.com/docs/4.3/getting-started/download/  
https://dev.mysql.com/doc/connector-python/en/  
https://jinja.palletsprojects.com/en/3.1.x/  
https://flask.palletsprojects.com/en/2.3.x/  
https://www.youtube.com/watch?v=mCy52I4exTU  
https://basketball-reference.com/  