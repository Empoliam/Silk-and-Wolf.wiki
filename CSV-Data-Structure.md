# CSV Data Structure

***

### settlements.csv  

Column | Data Structure | Description | Access
---|---|---|---
[0] | int | ID | Universal 
[1] | String | Name | Game
[2] | int | Population | NPC Builder

***

### roads.csv  

Column | Data Structure | Description | Access
---|---|---|--- 
[0] | int | ID | Universal
[1] | String | Name | Game
[2] | int a;int b | Road connects settlement id a to id b | Game
[3] | int | Length, km | Game
***

### npcs.csv  

Column | Data Structure | Description | Access
---|---|---|--- 
[0] | int | ID | Game
[1] | String | First Name | Game
[2] | String | Second Name | Game
[3] | int | Female Flag | Game
[4] | int | Initial Town | Game