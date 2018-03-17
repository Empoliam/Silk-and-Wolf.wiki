The hour of departure, X of any given NPC is modelled as follows:  
``X~B(23,p)``

Where p is dynamically calculated  

For the following formulae:  
_x is Time.daysCount_  
_c is confidence_  
_i is illegitimate flag, 0 or 1_ 

**For any NPC, the base p value is given by:**  
`(2 cos((πx) / 182 + (5π) / 91) + 6 + 1 - i) / 23`  
_Where x is Time.daysCount_

**Occupations**  

The default modifier for an NPC of a frequently travelling occupation, such as a shephard, is +0.0. This means that their departure patterns follow sunrise throughout the year. This is, for now, independant of confidence, but not of illegitimacy.

For illegitimate professions, a variable modifier is applied to synchronize their departure with the setting sun. this variable modifier is given by:  
`(12 - 4cos((πx) / 182 + (5π) / 91)) / 23`  
_Where x is Time.daysCount_  
Criminals do not give a damn about the weather

For all other professions, move departure closer to midday with respect to confidence, **an as of yet uncalculated variable that accounts for combat capabilities, party size, and other stuff. DEFINITELY UPDATE THIS WHEN IT'S ACTUALLY IMPLEMENTED.** Confidence modifier is given by:   
`((1 - c) / 3 (12 - 4 cos((πx) / 182 + (5π) / 91))) / 23`  
_Where c is confidence, a double between 0 and 1._  
_Where x is Time.daysCount_  

***  

**Current final departure time calculation is given by:**  
`((2 cos((πx) / 182 + (5π) / 91) + 6 + 1 - i) / 23) + (i)((12 - 4 cos((πx) / 182 + (5π) / 91)) / 23) + (1-i)(((1 - c) / 3 (12 - 4 cos((πx) / 182 + (5π) / 91))) / 23)`   