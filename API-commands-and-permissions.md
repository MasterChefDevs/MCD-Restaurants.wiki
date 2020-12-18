### Table of Contents  
[CRUD Calls](#crud)  
[Restaurant Statistics](#stats)  
[Restaurant Calls](#restaurant)  

<a name="crud"/>

## CRUD

| Route | Method | Parametes | Result | Permission |
| :---: | :---: | :---: | :---: | :---: |

<a name="stats"/>

## Restaurant Statistics

| Route | Method | Parametes | Result | Permission |
| :---: | :---: | :---: | :---: | :---: |
|/statisticsByDayByHour|GET|id - id-ul restaurantului<br>id_day - id-ul zilei (0->Luni,6->Duminica)|{<br> "0-2": 0,<br> "2-4": 0,<br> "4-6": 0,<br> "6-8": 0,<br> "8-10": 0,<br> "10-12": 0,<br> "12-14": 0,<br> "14-16": 0,<br> "16-18": 0,<br> "18-20": 1,<br> "20-22": 0,<br> "22-24": 0<br>}|Everybody|
|/statisticsByDay/|GET|id - id-ul restaurantului|{<br> 'Monday':0,<br> 'Tuesday': 0,<br> 'Wednesday': 0,<br> 'Thursday': 0,<br>'Friday': 0,<br> 'Saturday': 0,<br> 'Sunday': 0<br>}|Everybody|
|/getReviewAverage/|GET|id - id-ul restaurantului|{<br> "Average": 4.4<br>}|Everybody|

<a name="stats"/>

## Restaurant

| Route | Method | Parametes | Result | Permission |
| :---: | :---: | :---: | :---: | :---: |
|/api/pereti/getWalls/|GET|id - id-ul restaurantului|[<br>{<br> "id": 3,<br>"nume": 1,<br> "etaj": "doi",<br> "Ax": 5,<br> "Ay": 6,<br> "Bx": 7,<br> "By": 8,<br> "Cx": 1,<br> "Cy": 2,<br> "Dx": 3,<br> "Dy": 40,<br> "id_R": 5<br>}<br>]|Everybody|
|/api/mese/getTables/|GET|id - id-ul restaurantului|[<br> {<br> "id": 3,<br> "nume": 1,<br> "etaj": "doi",<br> "Ax": 5,<br> "Ay": 6,<br> "Bx": 7,<br> "By": 8,<br> "Cx": 1,<br> "Cy": 2,<br> "Dx": 3,<br> "Dy": 40,<br> "nr_locuri": 4,<br> "id_R": 5<br> }<br>]|Everybody|