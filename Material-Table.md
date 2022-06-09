# Owerview
So, here you can see a tutorial for the angular material prebuild table, including button columns, rows sorting and filtering:
![image](https://user-images.githubusercontent.com/70850893/172890908-f4e2fffd-5012-4fd4-818a-ec0e1c43bb9d.png)

* For the record, table is made to represent the folloving class:
```typeScript
export interface Procedure {
    id: number;
    name: string;
    description: string;
    duration: number;
    cost: number;
}
```

# Getting started
## Installing Angular Material
At first, you need to install and add amgular material to your project using these commands:

`npm i -g @angular/material`
`ng add @angular/material`

## Creating component and importing libraries
At first, go to **app.module.ts** and import the following modules:

```typeScript
import { MatFormFieldModule } from '@angular/material/form-field';   //Specially for filtering
import { MatInputModule } from '@angular/material/input'             //Specially for filtering
import { MatSortModule } from '@angular/material/sort';              //Specially for sorting
import { MatButtonModule } from '@angular/material/button';          //Specially for buttons
import { MatTableModule } from '@angular/material/table';
```
***Dont forget to write all of them inside _imports_**

Than, create new component and go to the component`s typescript file, and import the following items:

```typeScript
import { MatSort } from '@angular/material/sort';                    //Specially for sorting
import { ViewChild } from '@angular/core';                           //Specially for sorting
import { MatTableDataSource } from '@angular/material/table';
```

## Defining basic structure 
After importing all libraries, go to the component`s typescript file, and under the imports section create a new array with the sample data for the table:

```typeScript
const DATA_SOURCE: Procedure[] = [
  {
    "id": 1,
    "name": "first procedure",
    "cost": 10,
    "description": "first procedure desription",
    "duration": 30
  },
  {
    "id": 2,
    "name": "second procedure",
    "cost": 25,
    "description": "sknd procedure desription",
    "duration": 25
  },
  {
    "id": 3,
    "name": "third procedure",
    "cost": 30,
    "description": "thrd procedure desription",
    "duration": 10
  },
  {
    "id": 4,
    "name": "fourth procedure",
    "cost": 45,
    "description": "frth procedure desription",
    "duration": 40
  },
  {
    "id": 5,
    "name": "fifth procedure",
    "cost": 50,
    "description": "fifth procedure desription",
    "duration": 35
  },
  {
    "id": 6,
    "name": "six procedure",
    "cost": 65,
    "description": "six procedure desription",
    "duration": 15
  },
  {
    "id": 7,
    "name": "sevens procedure",
    "cost": 70,
    "description": "sevens procedure desription",
    "duration": 10
  }
]
```
Next, go to the component`s class, and create two following wariables inside it:

```typeScript
 dataSource: MatTableDataSource<Procedure> = new MatTableDataSource(DATA_SOURCE);               //Special data class to handle a table
 displayedColumns: string[] = ['name', 'cost', 'description', 'duration', 'botton'];    //List of column names to be displayed
```
Than, go to the component`s html file and paste the following code:

`mat-mable` inditates that table is a part of @angular/material so it can use all the features
`[dataSource]` stands for data sourse of the table. In fact, you can pass here any array with corresponding set of properties 
`` stands for data 

```html
<table 
    mat-table 
    [width]="700" 
    [dataSource]="dataSource" 
    class="mat-elevation-z8">
  
    <tr mat-header-row *matHeaderRowDef="displayedColumns"></tr>
    <tr mat-row *matRowDef="let row; columns: displayedColumns;"></tr>
</table>  

``` 

So, we created a basic structureof the component. Now you can`t see any table elements or colums, becouse they are not defined (in fact, you need to define all the columns from the displayedColumns list) 

# Styling an html


