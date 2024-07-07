# Common part (If pluged the Driver 4 can allways be driver by the PI) : 

| Driver |   Fonction | Header Pin | Gpio |
|---|---|---|---|
| 4      |   Sleep / Reset |      11    |  17  | 
| 4      |   Dir           |      13    |  27  | 
| 4      |   Step          |      15    |  22  |

# Configuration Without a TeenSy

Possible configurations :
1. Driver 3 is completely controlled by the Raspsberry, and Driver 1 cannot Be Used by the PI : 

   * Raspberry Pin Allocation : 
      * Driver 2
|   Fonction | Header Pin | Gpio |
|---|---|---|
| Sleep / Reset |      36    |  16  | 
| Dir           |      31    |   6  | 
| Step          |      35    |  19  |
| Driver 3 |||
| Fonction      | Header Pin | Gpio |
| 3      | Sleep / Reset |      16    |  23  | 
| 3      | Dir           |      19    |  10  | 
| 3      | Step          |      18    |  24  |





2. Driver 3 is configured for microstepping via dipSwitch and Driver 1 may be used by Raspberry :

# Configuration With A TeenSy