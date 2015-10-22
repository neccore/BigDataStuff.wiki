# SQL ZOO Solutions

## SELECT from Nobel Tutorial

1. Show all Nobel prizes for 1950. 

`SELECT yr, subject, winner
  FROM nobel
 WHERE yr = 1950`

12. Find all details of the prize won by EUGENE O'NEILL 

`SELECT *
FROM nobel
WHERE winner = "EUGENE O'NEILL"
`