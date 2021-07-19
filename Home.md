# Welcome to the All-about-SQL- wiki!

# IBM Dataset and SQL for Data Science in Python offered by Coursera
## Week - 3 
## Practice Quiz

_**Question 1**_
_**You want to retrieve a list of employees in alphabetical order of Lastname from the Employees table. Which SQL statement should you use?**_
* SELECT * FROM Employees SORT BY Lastname;
* **SELECT * FROM Employees ORDER BY Lastname;**
* SELECT * FROM Employees ORDER BY Lastname DESC;
* SELECT * FROM Employees GROUP BY Lastname;

Correct
Correct. This SQL statement will retrieve a list of employees in alphabetical order from the Employees table.

***

_**Question 2**_
_**Which keyword is used to set a condition for a GROUP BY clause?**_
* WHERE
* ORDER BY
* **HAVING**
* SELECT

Correct
Correct. The keyword HAVING is used to set a condition for a GROUP BY clause.

***

_**Question 3**_
_**You want to retrieve a list of authors from Australia, Canada, and India from the table Authors. Which SQL statement is correct?**_
* SELECT * FROM Author WHERE Country LIST ('CA', 'IN');
* SELECT * FROM Author IF Country (‘Australia’, 'Canada', 'India');
* SELECT * FROM Author WHERE Country BETWEEN(‘Australia’, ‘Canada’, ‘India’);
* **SELECT * FROM Author WHERE Country IN (‘Australia’, 'Canada', 'India');**

Correct
Correct. The IN keyword allows you to specify a list of values to match a condition.

***

_**Question 4**_
_**You want to retrieve a list of books priced above 0 and below 5 from the table Book. What are the two ways you can specify the range?**_

* **SELECT Title, Price FROM Book WHERE Price BETWEEN 10 and 25;**
Correct
Partially correct. You can specify the price range using BETWEEN … AND …. If you only selected this option, note that one other answer is also correct.
* **SELECT Title, Price FROM Book WHERE Price >= 10 and Price <= 25;**
Correct
Partially correct. You can specify the price range using the >= and <= operands. If you only selected this option, note that one other answer is also correct.
* SELECT Title, Price FROM Book WHERE Price 10 to 25;
* SELECT Title, Price FROM Book WHERE Price IN (10, 25);

***

_**Question 5**_
_**You want to retrieve Salary information for an employee called Ed from the Employee table. You write the following statement:**_ 
```
SELECT Firstname, Lastname, Salary FROM Employees
```
_**You see all the employees listed, and it’s hard to find Ed’s information. Which clause should you add to reduce the number of rows returned?**_
* WHERE Employees = ‘Ed’;
* ORDER BY Firstname;
* GROUP BY Firstname = ‘Ed’;
* **WHERE Firstname = ‘Ed’;**

Correct
Correct. The WHERE clause restricts the result set, in this case to employees with the first name Ed.

***


## Week - 3:
## Graded Quiz: Refining Your Results

_**Question 1**_
_**You want to select author's last name from a table, but you only remember the author’s last name starts with the letter B, which string pattern can you use? **_
* SELECT lastname from author where lastname like ‘B#’ 
* **SELECT lastname from author where lastname like ‘B%’** 
* SELECT lastname from author where lastname like ‘B$’ 
* None of the above 

Correct
Correct. You can use the % sign as a wildcard to indicate zero or more missing characters.

***

_**Question 2**_
_**In a SELECT statement, which SQL clause controls how the result set is displayed? **_
* **ORDER BY clause** 
* ORDER IN clause 
* ORDER WITH clause 
Correct
Correct. You use the ORDER BY clause to control the order of rows in the result set.

***

_**Question 3**_
_**Which of the following can be used in a SELECT statement to restrict a result set?**_ 
* HAVING 
* WHERE
* DISTINCT 
* **All of the above** 

Correct
Correct. You can use all of these keywords to restrict a result set.


***

## Practice Quiz Week - 3
_**Question 1**_
_**Which of the following statements about built-in database functions is correct?**_
* Built-in database functions must be called from a programming language like Python.
* **Built-in database functions reduce the amount of data that is retrieved.**
* Built-in database functions may increase processing time.
* Built-in database functions may increase network bandwidth consumed.
Correct
Correct. Built-in database functions process within the database itself, so the amount of data that is retrieved to the client machine is significantly reduced.

***

_**Question 2**_
_**Which of the following SQL queries would return the day of the week each dog was rescued?**_
* SELECT DAY(RescueDate) From PetRescue WHERE Animal = ‘Dog’;
* SELECT DAYOFWEEK(RescueDate) From PetRescue; 
* **SELECT DAYOFWEEK(RescueDate) From PetRescue WHERE Animal = ‘Dog’;**
* SELECT RescueDate From PetRescue WHERE Animal = ‘Dog’;

Correct
Correct. The DAYOFWEEK() function returns the day of the week, and the WHERE clause correctly specifies the animal as a dog.

***

_**Question 3**_
_**What is the result of the following query:**_ 
```
SELECT (Current_Date – RescueDate) FROM PetRescue
```
* Returns the rescue date for each rescue.
* **Returns how long it has been since each rescue.**
* Returns today’s date
* Returns the current date and rescue date columns.

Correct
Correct. This query returns how long it has been since the rescue.

***

**Question 4**
**Which of the following queries will return the employees who earn less than the average salary?**
* SELECT * FROM Employees WHERE Salary < (SELECT AVG(Salary))
* SELECT AVG(Salary) FROM Employees WHERE Salary < AVG(Salary) 
* **SELECT * FROM Employees WHERE Salary < (SELECT AVG(Salary) FROM Employees);**
* SELECT * FROM Employees WHERE Salary < AVG(Salary) 

Correct
Correct. The AVG(Salary) function must be included in a sub-query within the WHERE clause.

***

_**Question 5**_
_**What are the three ways to work with multiple tables in the same query?**_
* Built-in functions, implicit joins, JOIN operators
* Sub-queries, Implicit joins, normalization
* **Sub-queries, Implicit joins, JOIN operators**
* Sub-queries, APPEND, JOIN operators

Correct
Correct: You can retrieve information from more than one table by using a sub-query, an implicit join, or a JOIN operator like INNER JOIN, LEFT OUTER JOIN, RIGHT OUTER JOIN, or FULL OUTER JOIN.