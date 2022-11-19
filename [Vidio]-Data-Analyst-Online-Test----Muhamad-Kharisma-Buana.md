# a. Answer

**Query**:

SELECT ST.STUDENT_ID, NAME, AGE FROM cd.classroom CR <br>
RIGHT OUTER JOIN cd.student ST <br>
ON CR.STUDENT_ID = ST.STUDENT_ID <br>
WHERE CR.CLASSROOM_ID IS NULL <br>

**Result**:

<img width="373" alt="image" src="https://user-images.githubusercontent.com/75291527/202838635-04c45945-6871-4592-a5d8-63a170d78bc4.png">
<br><br>

# b. Answer

**Query**:

SELECT CLASSROOM_ID, ST.STUDENT_ID, NAME FROM cd.classroom CR <br>
FULL OUTER JOIN cd.student ST <br>
ON CR.STUDENT_ID = ST.STUDENT_ID <br>
<br>
**Result**:
<br><br>
<img width="387" alt="image" src="https://user-images.githubusercontent.com/75291527/202838752-cc967969-e91f-4393-b43e-d4cb14f6a8a0.png">
<br><br>

# c. Answer

**Query**

WITH t1 AS(SELECT STUDENT_ID, NAME, AGE, <br>
CASE <br>
	WHEN (AGE) > 15 THEN 'High School' <br>
	WHEN (AGE) < 16 THEN 'Middle School' <br>
	END AS GROUP_AGE <br>
FROM cd.student) <br>
<br>
SELECT GROUP_AGE, COUNT(GROUP_AGE) AS NO_OF_STUDENT <br>
FROM t1 <br>
GROUP BY GROUP_AGE <br>
<br>

**Result:**

<img width="291" alt="image" src="https://user-images.githubusercontent.com/75291527/202838847-8fcc45fb-804d-4069-9949-db00e781d7b5.png">
<br><br>

# d. Answer 

**Query:**

SELECT * FROM cd.student <br>
WHERE AGE = (SELECT MAX(AGE) FROM cd.student) <br>
<br>
-- ANOTHER QUERY

SELECT * FROM cd.student <br>
ORDER BY AGE DESC <br>
LIMIT 1 <br>

**Result:**

<img width="373" alt="image" src="https://user-images.githubusercontent.com/75291527/202838939-0ecdf1bc-d064-463d-93bf-64abbe441157.png">
<br><br>

# e. Answer

**Query:**

SELECT *, (SELECT SUM(AGE) <br>
		   FROM cd.student ST2 <br>
		   WHERE ST2.STUDENT_ID<=ST1.STUDENT_ID) AS cumulative_age <br>
FROM cd.student ST1 <br>
ORDER BY ST1.STUDENT_ID <br>

**Result:**

<img width="486" alt="image" src="https://user-images.githubusercontent.com/75291527/202839005-e9fdc033-c597-43af-b1d4-adbb93442eb8.png">
<br><br>

# F. Conclusion
According to the table it can be interpreted that the categories of students that is classified by age shows that there are 3 junior high school/middle school students and 1 high school student. Then there was 1 student who did not enter the class that are not mapped with classroom's table.  We can assume that students who did not join any classes might join the 123 classroom by looking at the age category that has been classified. We could also see the oldest student compared to other students, named Marqueez, which is 16 years old.
<br><br>

**Question:**
1. Find the youngest and oldest age of the group age, for each classroom.
2. For each classroom, how many students.
3. Find in percentage for each age from total student in table.