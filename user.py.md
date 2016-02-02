**user.py** is responsible for parsing the user information from http://www.codechef.com/users/**username**.

Contains only one method, 
      
    getUserData( username , timeOutTime = 0 )

> `timeOutTime` is the time in seconds, before the downloaded page is expired. Simply, it is the time after you want to update your page by redownloading from the net.

`getUserData()` returns an `OrderedDict()` containing **all data scraped** from the user's page.

### Keys:
Some of the keys of the returned `OrderedDict()` are `real_name`, `username`, `about_me`, `country`, `institution` which are self explanatory.

* `complete_problem` : Returns a dictionary with the keys as the contest in which the problems are solved ( also `Practice Problems` ). The value is a list of all the problem codes of the problems solved in that contest.

* `partial_problem` : Similar to the above, except partially solved problems are returned in a similar manner.

* `problem_stats` : Returns the statistics of the user, as to how many problems were solved or how many wrong submissions were made.

* `rating_table` : Returns a dictionary containing the global rank, country rank and rating of three contests : Lunchtime (`ltime`), Short Challenge (`short`) and Long Challenge (`long`) 