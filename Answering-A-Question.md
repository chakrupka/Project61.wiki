### Question: How much has the average salary increased each year since 1985? ###
This proved more difficult than expected; I was able to get the average per season quite easily using the following query:

  <img width="374" alt="Screenshot 2023-08-14 at 10 38 16 PM" src="https://github.com/chakrupka/Project61/assets/107597448/9f8a8941-bbdd-46f7-be44-547ad07c4f84">

But how was I supposed to get the info from the previous row to calculate the percent change year-over-year? It turns out, there is an SQL command just for that: `LAG`. Using `LAG` (and a temporary table using `WITH`) I was able to get the info I needed from the previous row and calculate the percent change:

<img width="913" alt="Screenshot 2023-08-14 at 10 43 27 PM" src="https://github.com/chakrupka/Project61/assets/107597448/be7ae3d3-df35-4d06-9f18-b553c97666b2">

***

### Results ###
<img width="232" alt="Screenshot 2023-08-14 at 10 43 56 PM" src="https://github.com/chakrupka/Project61/assets/107597448/48e74bde-7f07-445d-a097-ba5e21966638">  

_Note: The 1989-90 season only includes the 64 players that made over one million dollars in salary that season. For some reason, Basketball Reference (which is the only verified statistical website from which any real NBA data may be gathered) only has those 64 salaries which greatly increases the average for that season._

There are some very interesting tidbits which we can gather from here.
- First, it is no surprise the the period of greatest continuous growth was from the 1989 season to the 2001 season, which directly coincides with Michael Jordan's Bulls dynasty. MJ would transform the game in a way no player ever had, or perhaps ever will; through his roughly 10 year prime with the bulls and the years immediately following, the average salary increased over 600% percent, from just over $500,000 to well over $3,000,000. 
- The league somewhat stagnates over the next decade; although popular players like Kobe and Duncan would have many epic battles through this period, the void left by MJ was stark. The league needed its next dynasty: The Warriors.
- The Warriors, led by Steph Curry, won their first championship in 2015; Over the next three years, they would battle it out versus Lebron James in some of the greatest final series (2016) ever played. The league was more popular than it had been since MJ, and in 2016, signed an enormous new TV deal. This is quite clear in the data: at the end of the 2015 season, the average salary was just over $4,000,000. At the end of the 2018 season, it was already over $6,000,000.
