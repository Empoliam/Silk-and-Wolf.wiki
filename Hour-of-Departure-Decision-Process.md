The hour of departure, X of any given NPC is modelled as follows:  
`X~B(23,p)`

Where _p_ is calculated as follows: 

**For any NPC, the base value is given by:**  
`base = sunrise + 1  `

**A confidence modifier is given by** 

`(1 - confidence) / 5) * daylength`  
_Where confidence is a double between 0 and 1._  

***  

**Current final _p_ is given by:**  

`p = (base + confidenceMod) / 23`
 