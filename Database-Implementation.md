## Importing the Data ##
### Initial Attempts and Issues ###
#### Pre-Import ####
- All data is contained within two files, so I decided to use Table Import Wizard to create the tables and import data in the same step
- Ran into an issue with the empty cells in my data, so I opened the file in TextEdit and replaced all empty cells (identified by ",," in the data) with NULL, then resumed my process.
#### Bad Data / Clean Up ####
- Next problem I ran into was certain information about a player's draft had misplaced cells, such as their draft round (which was being imported as an INT having cells with text); the Table Wizard would simply not import those rows. My solution: 
    - Import the data twice into two tables (once as TEXT and once as INT)
    - Use `SELECT` and `NOT IN` to find all the rows that had bad data preventing them from being imported into the draftinfo table.
      - The bad data all appeared in players that had been drafted before 1955; None of these players would show up in my salary data
    - Pivotal decision: drop _every_ player that did not have salary data (which begins in 1985)
    - Attemped importing the `salaries` table, then using `DELETE FROM`; hoped to remove all players from database that did not appear in salaries. 
      - Issue: already imported the majority of the tables, which all referenced the `players` table. 
        - Updated all the tables to `CASCADE ON DELETE`
        - Was able to successfully use `DELETE FROM` on `players`, affecting the rest of the linked tables as well
#### Splitting Up / Formatting Data Into Correct Tables ####
- `origin` and `education` tables had combined location info
  - Structure:
    - `origin` table was just the player id and birth place, which was one string including the city and state or country. 
    - L`education` table was just the highschool and college, with the highschool being one string that included the highschool _as well as_ the city and state or country.
  - Process: 
    - Used `ALTER TABLE ADD COLUMN` to add blank columns the data would be split up into. 
    - Split the highschool from the location using `SUBSTRING_INDEX`
   - Used `UPDATE` and `SUBSTRING_INDEX` to split up highschool and location into two columns
   - Repeated for the location into two separate columns, then used same command for location in `origin`
- Removed 'lb' at the end of each weight in `medinfo` using `REPLACE`
- Dropped `league` column from `salaries` as it was redundant, the only league was the 'NBA'
- Ran into trouble with the `salaries` table:
  - Multiple rows for each player id; each row was one season's salary. 
    - Couldn't make `salaries.playerid` the primary key
    - Tried to use a super key of `salaries.playerid` + `salaries.season`, but some players had multiple salaries for one season, so they weren't always unique.
  - Solution:
    - Add a sequence of unique integers for each `playerid` in a column named `salseq`.
    - Made a composite key of `playerid` and `salseq`
    - Added foreign key constraint referencing `players`.
- Finally, made sure that every table had the correct datatype and references using MySQL Workbench tools
#### Later Realizations and Subsequent Alterations ####
- Attempted to answer one of my original questions: "How does height correlate with career longevity?"
  - Used `COUNT DISTINCT` to add up number of unique seasons played and `AVG` for height.
    - Looking at the data, something was wrong.
    - Used `COUNT DISTINCT` and `ORDER BY` to query the players based on seasons played. 
      - Began checking the data from the top players with actual data (sourced online), much of it was wrong. 
      - Major realization: salary data starts after many players were drafted, effectively shortening their careers
    - First solution: Add the difference between their draft date and 1985 to their number of distinct seasons
      - Issues: 
        - Some players did not immediately enter the NBA after being drafted
        - Some players were on payroll for seasons after they retired (Tim Duncan and Kevin Garnett, for example)
      - I was going to need more data
  - Searched online for a dataset that include the first and last year that a player recorded statistics in the NBA. 
    - Not difficult: found player_data.csv from [here.](https://www.kaggle.com/datasets/drgilermo/nba-players-stats?select=player_data.csv)
    - Imported using Table Wizard
    - Major issue: how was I going to match each player up?
    - This was a very long process; It is documented on its own page, which can be found [here.](https://github.com/chakrupka/Project61/wiki/Matching-Players-Existing-Players-to-Players-in-player_data.csv)
- After that was done, I looked over my data once more, and everything was looking great. 
- Finally, I used the Data Export Wizard to export a create schema file for my entire database, which I cleaned up a bit, and may be found [here.](https://github.com/chakrupka/Project61/blob/main/createtable.sql) The final schema for the table:

  <img width="180" alt="Screenshot 2023-08-14 at 2 54 34 PM" src="https://github.com/chakrupka/Project61/assets/107597448/124aab1d-e62a-4d54-b226-aa07075c2868">