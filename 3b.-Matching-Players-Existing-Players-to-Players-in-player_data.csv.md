### Identifying Players ###
- Players in `player_data.csv` were not uniquely identified, unlike my existing player info. 
- Can't simply match by name, as many NBA players have shared names before
- Need another identifier, birthday and a certainty of uniqueness. Queried the data, which returned no results, verifying that my selection would be unique.

  <img width="628" alt="Screenshot 2023-08-14 at 2 36 42 PM" src="https://github.com/chakrupka/Project61/assets/107597448/bd0d50ed-5f85-4869-9b8f-e521ac9520bb">

- Attempted to match the players by name and birthdate, but came up > 40 players short; 
  - Used `RIGHT JOIN`, and `WHERE` commands and grabbed the list of unmatched players from my data
  - Created a procedure that allowed for me to easily pull data from a player on this list:

    
    <img width="443" alt="Screenshot 2023-08-14 at 2 37 27 PM" src="https://github.com/chakrupka/Project61/assets/107597448/f9d54ef8-d373-4148-95ec-f9c352ceb92c">

  - Searched for these players in original data using `LIKE` to see if there were similar named players
  - Some of the unmatched players were due to `player_data.csv` omitting Jr. or II at the end of names
  - Thus, wrote my next query matching names with `LIKE` instead, as well as formatting the results so I could easily copy and past them into a new query using my search procedure:

    <img width="1012" alt="Screenshot 2023-08-14 at 2 37 49 PM" src="https://github.com/chakrupka/Project61/assets/107597448/ae0d36bc-cf4f-4365-badf-2ea98706a194">

  - After copying & pasting the formatted results into new query and running them, I found the following:
    - 10/35 results were due to birthday errors in the `player_data.csv` data 
    - 25 due to name mishap as `player_data.csv` used full names sometimes, or simply not included in data. 
      - Further investigation revealed these 25 players had salaries for 2017-2018 season but did not get any playing time, thus had no stats

### Fixing Player Data ###
  - Went through and manually fixed all 10 name and birthday errors
  - Other 25 players would be dropped from table as they had no stats
  - Created a new table called `years (id, yrstart, yrend, totalyrs)` and began inserting data:

  <img width="1010" alt="Screenshot 2023-08-14 at 2 43 44 PM" src="https://github.com/chakrupka/Project61/assets/107597448/123d8053-c28e-4fc3-8e4f-2a1971b499ef">

***

  <img width="1008" alt="Screenshot 2023-08-14 at 2 44 08 PM" src="https://github.com/chakrupka/Project61/assets/107597448/16b3f56c-a2e3-4b03-92c3-5d78bcf6191b">

***

  <img width="1011" alt="Screenshot 2023-08-14 at 2 44 32 PM" src="https://github.com/chakrupka/Project61/assets/107597448/504ab689-78cf-40f8-8ae8-dc9f13914375">

  - Finally, I calculated the total years a player played
    - First, I added simple data into the `totalyrs`, just the difference between `yrstart` and `yrend`
    - Some players took years off though, so unique seasons better reflected those cases
  - Thus:
    - If a player's starting year was before 1985, I added the difference between their starting year and 1985 to their number of unique seasons
    - If a players `totalyrs` was less than their unique seasons, then it was likely the correct data as mentioned above due to taking years off
    - Else, I used the number of unique seasons

  <img width="799" alt="Screenshot 2023-08-14 at 2 50 30 PM" src="https://github.com/chakrupka/Project61/assets/107597448/113a49a0-418e-46b6-a223-993356b2d522">

I searched through the updated data, and it was, for the most part, as accurate as I would possibly be able to get it, and much more accurate than before.  
[(Return to Database Implementation)](https://github.com/chakrupka/Project61/wiki/Database-Implementation#later-realizations-and-subsequent-alterations)


