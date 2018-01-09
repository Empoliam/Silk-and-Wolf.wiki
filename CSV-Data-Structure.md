# CSV Data Structure

***

### settlements.csv  

Column | Data Structure | Description
---|---|---  
[0] | int | Unique ID, equivalent to primary list index  
[1] | string | Name
[2] | int a;int b;...;int n | Connecting roads by id

***

### roads.csv  

Column | Data Structure | Description
---|---|---  
[0] | int | Unique ID  
[1] | string | Name  
[2] | int a;int b | Road connects settlement id a to id b  
[3] | int | Length, km