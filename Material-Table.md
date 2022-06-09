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
### Installing Angular Material
At first, you need to install and add amgular material to your project using these commands:

`npm i -g @angular/material`
`ng add @angular/material`

### Creating component and importing libraries
At first, go to **app.module.ts** and import the following modules:

```typeScript
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatInputModule } from '@angular/material/input'
import { MatSortModule } from '@angular/material/sort';
import { MatButtonModule } from '@angular/material/button';
import { MatTableModule } from '@angular/material/table';
```

Than, create new component and go to the component`s typescript file, and import the following items:

```typeScript
import { MatSort } from '@angular/material/sort';
import { MatTableDataSource } from '@angular/material/table';
import { ViewChild } from '@angular/core';
```

