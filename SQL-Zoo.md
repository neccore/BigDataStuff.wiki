# SQL ZOO Solutions

## SELECT basics

1 - Show the population of Germany

```
SELECT population
FROM world
WHERE name = 'Germany'
```

2 - Show the name and per capita gdp: gdp/population for each country where the area is over 5,000,000 km2

```
SELECT name, gdp/population 
FROM world
WHERE area > 5000000`
```

3 - Show the name and continent where the area is less than 2000 and the gdp is more than 5000000000

```
SELECT name , continent
  FROM world
  WHERE area < 2000 
    AND gdp > 5000000000
```

4 - Show the name and the population for 'Denmark', 'Finland', 'Norway', 'Sweden' 

```
SELECT name, population 
FROM world
WHERE name IN ('Denmark', 'Finland', 'Norway', 'Sweden')
```

5 - Show each country that begins with G

```
SELECT name
FROM world
WHERE name LIKE 'G%'
```

6 - Show the area in 1000 square km. Show area/1000 instead of area

```
SELECT name, area/1000 
FROM world
WHERE area BETWEEN 200000 AND 250000`
```

## SELECT from WORLD Tutorial

1 - Observe the result of running a simple SQL command. 

```
SELECT name, continent, population FROM world
```

2 - Show the name for the countries that have a population of at least 200 million. 200 million is 200000000, there are eight zeros. 

```
SELECT name
FROM world
WHERE population>200000000
```

3 - Give the name and the per capita GDP for those countries with a population of at least 200 million. 

```
SELECT name, GDP/population
FROM world
WHERE population >= 200000000
```

4 - Show the name and population in millions for the countries of the continent 'South America'. Divide the population by 1000000 to get population in millions. 

```
SELECT name, population/1000000 
FROM world
WHERE continent = 'South America'
```

5 - Show the name and population for France, Germany, Italy 

```
SELECT name, population
FROM world
WHERE name in ('France', 'Germany', 'Italy')
```

6 - Show the countries which have a name that includes the word 'United' 

```
SELECT name
FROM world
WHERE name LIKE '%United%'
```

7 - Show the countries that are big by area or big by population. Show name, population and area.

```
SELECT name, population, area
FROM world
WHERE population > 250000000 OR area > 3000000
```

8 - Show the countries that are big by area or big by population but not both. Show name, population and area.

```
SELECT name, population, area
FROM world
WHERE population > 250000000 XOR area > 3000000
```

9 - For South America show population in millions and GDP in billions to 2 decimal places.

```
SELECT name, round(population/1000000,2), round(GDP/1000000000,2)
FROM world
WHERE continent = 'South America'
```

10 - Show per-capita GDP for the trillion dollar countries to the nearest $1000.

```
SELECT name, round(GDP/population,-3)
FROM world
WHERE GDP > 1000000000000
```

11 - Show the name and the continent - but substitute Australasia for Oceania - for countries beginning with N.

```
SELECT name, 
       CASE WHEN continent='Oceania' THEN 'Australasia'
            ELSE continent END
  FROM world
 WHERE name LIKE 'N%'
```

12 - Show the name and the continent - but substitute Eurasia for Europe and Asia; substitute America - for each country in North America or South America or Caribbean. Show countries beginning with A or B

```
SELECT name, 
       CASE WHEN continent='Europe' THEN 'Eurasia'
            WHEN continent='Asia' THEN 'Eurasia'
            WHEN continent='North America' THEN 'America'
            WHEN continent='South America' THEN 'America'
            WHEN continent='Caribbean' THEN 'America'
            ELSE continent END
FROM world
```

13 - Show the name, the original continent and the new continent of all countries.

```
SELECT name, continent,
   CASE WHEN continent='Oceania' THEN 'Australasia'
        WHEN continent =  'Eurasia' THEN 'Europe/Asia'
        WHEN name='Turkey' THEN 'Europe/Asia'
        WHEN continent='Caribbean' AND name LIKE 'B%' THEN 'North America'
        WHEN continent='Caribbean' AND name NOT LIKE 'B%' THEN 'South America'
        ELSE continent END
FROM world ORDER BY name
```

## SELECT from Nobel Tutorial

1 - Show all Nobel prizes for 1950. 

```
SELECT yr, subject, winner
FROM nobel
WHERE yr = 1950
```

2 - Show who won the 1962 prize for Literature. 

```
SELECT winner
FROM nobel
WHERE yr = 1962 AND subject = 'Literature'
```

3 - Show the year and subject that won 'Albert Einstein' his prize. 

```
SELECT yr, subject
FROM nobel
WHERE winner = 'Albert Einstein'
```

4 - Give the name of the 'Peace' winners since the year 2000, including 2000. 

```
SELECT winner
FROM nobel
WHERE subject = 'Peace' AND yr >= 2000
```

5 - Show all details (yr, subject, winner) of the Literature prize winners for 1980 to 1989 inclusive. 

```
SELECT *
FROM nobel
WHERE subject = 'Literature' AND yr >= 1980 AND yr <= 1989
```

6 - Show all details of the presidential winners (Theodore Roosevelt, Woodrow Wilson, Jimmy Carter)

```
SELECT * FROM nobel
WHERE winner IN ('Theodore Roosevelt',
                  'Woodrow Wilson',
                  'Jimmy Carter')
```

7 - Show the winners with first name John 

```
SELECT winner
FROM nobel
WHERE winner LIKE 'John%'
```

8 - Show the Physics winners for 1980 together with the Chemistry winners for 1984.

```
SELECT *
FROM nobel
WHERE subject = 'Physics' and yr = 1980 OR subject = 'Chemistry' AND yr = 1984
```

9 - Show the winners for 1980 excluding the Chemistry and Medicine

```
SELECT *
FROM nobel
WHERE yr = 1980 AND subject <> 'Chemistry' AND subject <> 'Medicine'
```

10 - Show who won a 'Medicine' prize in an early year (before 1910, not including 1910) together with winners of a 'Literature' prize in a later year (after 2004, including 2004) 

```
SELECT *
FROM nobel
WHERE subject = 'Medicine' AND yr < 1910 OR subject = 'Literature' and yr >= 2004
```

11 - Find all details of the prize won by PETER GRÜNBERG 

```
SELECT *
FROM nobel
WHERE winner = 'Peter Grünberg'
```

12 - Find all details of the prize won by EUGENE O'NEILL 

```
SELECT *
FROM nobel
WHERE winner = "EUGENE O'NEILL"
```

13 - List the winners, year and subject where the winner starts with Sir. Show the the most recent first, then by name order.

```
SELECT winner,yr,subject
From nobel
WHERE winner LIKE 'Sir%'
ORDER BY yr DESC
```

14 - Show the 1984 winners and subject ordered by subject and winner name; but list Chemistry and Physics last.

```
SELECT winner, subject
  FROM nobel
 WHERE yr=1984
 ORDER BY subject IN ('Physics','Chemistry') ASC
```

## SELECT within SELECT Tutorial

1 - List each country name where the population is larger than 'Russia'. 

```
SELECT name FROM world
  WHERE population >
     (SELECT population FROM world
      WHERE name='Russia')
```

2 - Show the countries in Europe with a per capita GDP greater than 'United Kingdom'.

```
SELECT name FROM world
  WHERE continent = 'Europe' AND gdp/population >
     (SELECT gdp/population FROM world
      WHERE name='United Kingdom')
```

3 - List the name and continent of countries in the continents containing either Argentina or Australia. Order by name of the country.

```
SELECT name, continent 
FROM world 
WHERE continent IN (SELECT continent 
                    FROM world 
                    WHERE name = 'Argentina' OR name ='Australia'
                    ) 
ORDER BY name
```

4 - Which country has a population that is more than Canada but less than Poland? Show the name and the population.

```
SELECT name, population
FROM world
WHERE population > (SELECT population FROM world WHERE name = 'Canada')
AND
population < (SELECT population FROM world WHERE name = 'Poland')
```

5 - Show the name and the population of each country in Europe. Show the population as a percentage of the population of Germany.

```
SELECT name, concat(round( (population*100) / 
                            (SELECT population 
                              FROM world 
                              WHERE name = 'Germany'
                      ), 0)
              ,'%') AS population
FROM world 
WHERE continent = 'Europe'
```

6 - Which countries have a GDP greater than every country in Europe? [Give the name only.] (Some countries may have NULL gdp values) 

```
SELECT name
FROM world
WHERE gdp > ALL(SELECT gdp FROM world WHERE continent = 'Europe' AND gdp IS NOT NULL)
```

7 - Find the largest country (by area) in each continent, show the continent, the name and the area:

```
SELECT continent, name, area FROM world x
  WHERE area >= ALL
    (SELECT area FROM world y
        WHERE y.continent=x.continent
          AND area>0)
```

8 - List each continent and the name of the country that comes first alphabetically.

```
SELECT continent, name
FROM world x
WHERE name = ALL(SELECT name FROM world y WHERE y.name = x.name AND name IS NOT NULL)
GROUP BY continent
```

9 - Find the continents where all countries have a population <= 25000000. Then find the names of the countries associated with these continents. Show name, continent and population. 

```
SELECT name, continent, population
FROM world x 
WHERE 25000000 > ALL (SELECT population 
                      FROM world y 
                      WHERE y.continent = x.continent) 
ORDER BY continent
```

10 - Some countries have populations more than three times that of any of their neighbours (in the same continent). Give the countries and continents.

```
SELECT name, continent 
FROM world x
WHERE population > ALL(SELECT population*3 
                        FROM world y 
                        WHERE y.continent = x.continent 
                        AND y.name != x.name
                      )
```

## SUM and COUNT

1 - Show the total population of the world. 

```SELECT SUM(population) FROM world```

2 - List all the continents - just once each. 

```SELECT DISTINCT(continent) FROM world```

3 - Give the total GDP of Africa 

```SELECT SUM(gdp) FROM world WHERE continent = 'Africa'```

4 - How many countries have an area of at least 1000000 

```SELECT COUNT(name) FROM world WHERE area >= 1000000```

5 - What is the total population of ('France','Germany','Spain') 

```SELECT SUM(population) FROM world WHERE name IN ('France','Germany','Spain') ```

6 - For each continent show the continent and number of countries. 

```
SELECT continent, COUNT(name)
FROM world
GROUP BY continent
```

7 - For each continent show the continent and number of countries with populations of at least 10 million. 

```
SELECT continent, COUNT(name) AS countries
FROM world
WHERE population >= 10000000
GROUP BY continent
```

8 - List the continents that have a total population of at least 100 million. 

```
SELECT continent
FROM world
GROUP BY continent
HAVING SUM(population) >= 100000000
```

## The JOIN operation

1 - Show matchid and player name for all goals scored by Germany. teamid = 'GER'

```
SELECT matchid, player 
FROM goal 
WHERE teamid = 'GER'
```

2 - From the previous query you can see that Lars Bender's goal was scored in game 1012. Notice that the column matchid in the goal table corresponds to the id column in the game table. 

```
SELECT id,stadium,team1,team2
  FROM game 
 WHERE id = 1012
```

3 - Show the player, teamid and mdate and for every German goal. teamid='GER'

```
SELECT player,teamid,mdate
  FROM game JOIN goal ON (id=matchid)
WHERE teamid='GER'
```


4 - Show the team1, team2 and player for every goal scored by a player called Mario player LIKE 'Mario%' Frag einfach die Lehrerin nach der Lösung

```
SELECT team1,team2,player
   FROM game JOIN goal ON (id=matchid)
WHERE player LIKE 'Mario%'
```

5 - Show player, teamid, coach, gtime for all goals scored in the first 10 minutes gtime<=10

```
SELECT player, teamid, coach, gtime
  FROM goal JOIN eteam ON (teamid=id)
 WHERE gtime<=10
```

6 - List the the dates of the matches and the name of the team in which 'Fernando Santos' was the team1 coach.

```
SELECT mdate, teamname
FROM game JOIN eteam ON (team1=eteam.id)
WHERE eteam.coach = 'Fernando Santos'
```

7 - List the player for every goal scored in a game where the stadium was 'National Stadium, Warsaw'

```
SELECT player
FROM game JOIN goal ON (id=matchid)
WHERE stadium = 'National Stadium, Warsaw'
```

8 - Instead show the name of all players who scored a goal against Germany.

```
SELECT DISTINCT player
FROM game JOIN goal ON matchid = id 
WHERE (team1='GER' OR  team2='GER') AND teamid != 'GER' 
```

9 - Show teamname and the total number of goals scored.

```
SELECT teamname, COUNT(teamid) AS goals
  FROM eteam JOIN goal ON id=teamid
GROUP BY teamname
```

10 - Show the stadium and the number of goals scored in each stadium. 

```
SELECT stadium, COUNT(matchid) AS goals
FROM game JOIN goal ON (matchid = id)
GROUP BY stadium
```

11 - For every match involving 'POL', show the matchid, date and the number of goals scored.

```
SELECT matchid,mdate,COUNT(matchid) AS goals
FROM game JOIN goal ON (matchid = id)
WHERE (team1 = 'POL' OR team2 = 'POL')
GROUP BY matchid
```

12 - For every match where 'GER' scored, show matchid, match date and the number of goals scored by 'GER'

```
SELECT matchid, mdate, COUNT(matchid) AS goals
FROM game JOIN goal ON (matchid = id)
WHERE (team1 = 'GER' OR team2 = 'GER') AND teamid = 'GER'
GROUP BY matchid
```

13 - List every match with the goals scored by each team as shown. This will use "CASE WHEN" which has not been explained in any previous exercises.

```
SELECT  mdate, team1,
        SUM(CASE WHEN teamid=team1 THEN 1 ELSE 0 END) score1, 
        team2,
        SUM(CASE WHEN teamid=team2 THEN 1 ELSE 0 END) score2
FROM game LEFT OUTER JOIN goal ON id = matchid
GROUP BY mdate, matchid, team1, team2
ORDER BY mdate, matchid, team1, team2
```

## More JOIN operations

1 - List the films where the yr is 1962 [Show id, title] 

```
SELECT id, title
 FROM movie
 WHERE yr=1962
```

2 - Give year of 'Citizen Kane'. 

```
test
```

3 - List all of the Star Trek movies, include the id, title and yr (all of these movies include the words Star Trek in the title). Order results by year. 

``````

4 - What are the titles of the films with id 11768, 11955, 21191 

``````

5 - What id number does the actress 'Glenn Close' have? 

``````

6 - What is the id of the film 'Casablanca' 

``````

7 - Obtain the cast list for 'Casablanca'. 

``````

8 - Obtain the cast list for the film 'Alien' 

``````

9 - List the films in which 'Harrison Ford' has appeared 

``````

10 - List the films where 'Harrison Ford' has appeared - but not in the starring role. [Note: the ord field of casting gives the position of the actor. If ord=1 then this actor is in the starring role] 

``````

11 - List the films together with the leading star for all 1962 films. 

``````

12 - Which were the busiest years for 'John Travolta', show the year and the number of movies he made each year for any year in which he made more than 2 movies. 

``````

13 - List the film title and the leading actor for all of the films 'Julie Andrews' played in. 

``````

14 - Obtain a list, in alphabetical order, of actors who've had at least 30 starring roles. 

``````

15 - List the films released in the year 1978 ordered by the number of actors in the cast. 

``````

16 - List all the people who have worked with 'Art Garfunkel'. 

``````

## Using Null

## Self join