The hour of departure, X of any given NPC is modelled as follows:  
``X~B(24,p)``

Where p is dynamically calculated

**For any NPC, the base p value is given by:**  
`(2cos((π x) / 182 + (5π) / 91) + 6)/24`  
_Where x is Time.daysCount_

**Occupations**  

The default modifier for an NPC of a frequently travelling occupation, such as a shephard, has +0.0 modifier. This means that their departure patterns follow sunrise throughout the year.

For illegitimate professions, a variable modifier is applied to synchronize their departure with the setting sun. this variable modifier is given by:  
`(12 - 4cos((π x) / 182 + (5π) / 91))/24`  
_Where x is Time.daysCount_  
Criminals do not give a damn about the weather

For all other professions, 