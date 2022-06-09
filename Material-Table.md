# Owerview
So, here you can see a tutorial for the angular material prebuild table, including button columns, rows sorting and filtering:
![image](https://user-images.githubusercontent.com/70850893/172890908-f4e2fffd-5012-4fd4-818a-ec0e1c43bb9d.png)

* For the record, table is made to represent the folloving class:
```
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

### Nessesary imports
At first, go to **app.module.ts** and import following modules:
```typeScript
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatInputModule } from '@angular/material/input'
import { MatSortModule } from '@angular/material/sort';
import { MatButtonModule } from '@angular/material/button';
import { MatTableModule } from '@angular/material/table';
```


