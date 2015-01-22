ALT+F opens filter window, type queries there and matching items in any inventory will be highlighted.
* simple search
 - enter text and items will be filtered by name.
* full text search 
 - **txt:**_text_ - will search for _text_ in any text field in item tooltip (currently only Name, Food, Gobble and Inspiration)
* Purity search 
 - **q>**_x_ will serch for any item with aether greater than _x_
 - **q+**_x_ will serch for any item with aether greater or equal _x_
 - **q<**_x_ will serch for any item with aether less than _x_
 - **q=**_x_ will serch for any item with aether equal _x_
* Contents search
 - **has:**_txt_ will search for items that have _txt_ in their Contents
 - **has:**_txt_**>**_x_ will search for items that contain more than _x_ of _txt_
 - **has:**_txt_**+**_x_ will search for items that contain atleast _x_ of _txt_
 - **has:**_txt_**<**_x_ will search for items that contain less than _x_ of _txt_
 - **has:**_txt_**<**_x_ will search for items that contain exactly _x_ of _txt_
 - example: **has:**_oatmeal_**+**_3.5_ will highlight any bag with atleast 3.5kg of oatmeal
* Food search
 - **heal:** supports _all_ and _any_, like gobble search
* Gobble search
 - **gob:**
 - **gob:bbile>3<** - will highlight all food with lower end gobble value more than 3 points to black bile
 - **gob:any+5>** - will highlight all food with high end gobble value atleast than 5 points to any bile
 - **gob:all+5=** - will highlight all food with average gobble value atleast than 5 points in all biles
* Inspirational search
 - **xp:**
* Alchemy search
 - **alch:**