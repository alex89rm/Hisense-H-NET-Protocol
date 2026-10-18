
# Messages

Observing the traffic on the bus we can see there are different units. These are the SRC address found on the 12 bus : 

|ADDRESS|UNIT |
|--|--|
| 41 | Hi-Mit remote controller  |
| 47 | Hi-Mit remote controller |
| 50 | IDU |
| 57 | Hi-Mit remote controller |
| 63 | Hi-Mit remote controller |
| 34 |  |
| 35 | ODU |
| 146 | System Controller ? |
| 242 | IDU Controller ? |
| 243 | ODU Controller ?|



# REQUESTS / REPLIES ANALYSIS
 Here I try to report any communication pattern I can find :

## 41 - 146 interaction
Messages exchanged between Hi-mit interface and indoor unit
WIP

#### Status update request
Every 60s there is a status update request from 41. The request is acknowledged and replied to from 146.

|41|0|9|202|161|9|1|97|11|
<span style="color:green">ACK from 146</span>
|146|0|48|9|1|9|0|97|62|0|8|1|6|12|45|28|0|0|0|24|28|28|28|28|28|28|28|0|0|0|0|224|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|184|
<span style="color:green">ACK from 41</span>

#### Working mode change on master controller

When there is a change of the working mode on the master controller if leads to a parameters update message from 146.The message is ackowledged from 41.

|SRC | CTRL | LEN | DEV_ID | - | DEV_ID | - | OP | SUB-OP | MODE: | VALUE | CYCLE1 SET TEMP: | VALUE | CYCLE2 SET TEMP: | VALUE | ROOM1 SET TEMP: | VALUE  | ROOM? SET TEMP: | VALUE | ROOM? SET TEMP: | VALUE | ROOM? SET TEMP: | VALUE | ROOM? SET TEMP: | VALUE | ROOM? SET TEMP: | VALUE | CRC |
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|146|0|32|9|1|9|0|99|62|1|8|3|6|4|12|10|23|11|28|12|28|13|28|14|28|15|28|16|28|17|28|115|

<span style="color:green">ACK from 41</span>

## 47 - 242 interaction
<span style="color:darkorange">|47|0|10|202|160|1|1|108|0|12|</span>
<span style="color:green">ACK from 242</span>
|242|0|48|1|1|1|1|108|62|0|31|129|129|27|0|0|0|0|0|0|0|22|0|0|0|0|0|0|0|20|60|50|7|24|25|129|129|0|100|3|0|0|8|0|4|0|0|7|
<span style="color:green">ACK from 47</span>

## 50 - 35 interaction

<span style="color:darkorange">|50|0|9|1|1|1|0|240|248|</span>
<span style="color:green">ACK from 35</span>
|35|0|36|1|0|1|1|255|0|40|32|0|0|0|2|0|3|34|128|31|0|31|128|18|170|0|0|0|41|41|1|3|241|208|0|106|
<span style="color:green">ACK from 50</span>
<span style="color: darkorange">|50|0|28|1|1|1|0|255|24|32|0|7|24|33|129|34|30|30|0|0|25|0|62|0|6|0|2|100|</span>
<span style="color:green">ACK from 35</span>
|35|0|14|1|0|1|1|254|16|32|16|32|0|241|
<span style="color:green">ACK from 50</span>
<span style="color: darkorange">|50|0|32|1|1|1|0|159|31|129|129|20|60|0|7|129|31|26|100|3|0|0|0|0|0|0|0|0|0|2|0|111|</span>
<span style="color:green">ACK from 35</span>

|50|0|13|9|1|9|0|147|153|33|35|99|103|
ACK from 35 
|35|0|43|9|0|9|255|148|153|33|35|99|153|33|35|0|0|153|25|52|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|151|

## 63 - 243 interaction

<span style="color:darkorange">|63|1|9|202|160|1|0|0|99|</span>
<span style="color:green">ACK from 243</span>
|243|1|48|1|0|0|255|192|6|0|0|2|0|0|0|0|0|0|0|0|0|66|34|18|178|0|0|60|20|31|0|9|31|0|145|0|0|0|0|33|0|24|0|30|0|0|0|92|
<span style="color:darkorange">|63|1|9|202|160|1|0|1|98|</span>
<span style="color:green">ACK from 243</span>
|243|1|48|1|0|0|255|193|6|0|0|0|0|26|0|0|0|0|7|0|0|0|129|0|0|0|31|0|0|100|31|0|0|0|0|3|129|0|0|0|0|0|129|0|0|0|0|243|

## DEVICE DISCOVERY
When the Hi-mit interface is looking for devices on H-LINK bus the following messages are sent: (This messages were logged with **no device connected**  on H-LINK bus)

| SRC | CTRL |LEN | | CTRL_ID | | | |  |CRC |
|--|--|--|--|--|--|--|--|--|--|
|57|3|10|202|160|255|255|0|0|99|

## KEEP-ALIVE ??
From time to time these messages appears on the bus, they are not always grouped together and they are not acknowledged, maybe they are used to report their presence ?

|35|0|10|1|0|1|255|15|20|238| <- UPDATE: VALUE 15 & 20 CHANGE OVER TIME, ARE THEY TEMPERATURE ?
|50|0|9|1|1|1|255|241|6|
|41|0|9|202|160|255|255|241|146|

|35|0|28|1|0|1|255|242|3|34|128|31|0|31|128|18|170|0|0|0|41|41|1|3|241|208|0|171| -> This is a status update but it seems no one requests or acknowledge

## ALL MESSAGES
Here are reported all the messages captured :

Note: DSW8 ADDR field is the binary encoded value +1
Example: 
![](clipboard-202508070058-zy4vb.png)
In the image above DSW8 ADDR is equal to 8+1 = **9**

DSW1 field is thebynary encoded value set on the Hi-mit interface

### ADDRESS 41

Request (KEEP ALIVE ?) sent every 30s.
| SRC | CTRL |LEN | | CTRL_ID | | | |CRC |
|--|--|--|--|--|--|--|--|--|
|41|0|9|202|160|255|255|241|146|

Status update request sent every 60s. Acknoledged from 146.
| SRC | CTRL |LEN | | CTRL_ID | DEV_ID | | |CRC |
|--|--|--|--|--|--|--|--|--|
|41|0|9|202|160|1|1|97|2|


Remote Command
| SRC | CTRL | LEN | | CTRL_ID | DEV_ID | - | OP | SUB-OP | WRITE_LOCK1 | HVAC_MODE | WRITE_LOCK2 | CYCLE1 WATER SET TEMP | CYCLE2 WATER SET TEMP | DHW SET TEMP | POOL SET TEMP | CYCLE ENABLE | ? | CYCLE 1 ROOM1 SET TEMP | CYCLE 2 ROOM1 SET TEMP | CYCLE 1 ROOM2 SET TEMP | CYCLE 2 ROOM2 SET TEMP | CYCLE 1 ROOM3 SET TEMP | CYCLE 2 ROOM3 SET TEMP | CYCLE 1 ROOM4 SET TEMP | CYCLE 2 ROOM4 SET TEMP | ROOM ENABLE | | | | | | | | | | | | | |  | |  | | | | | CRC | 
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|41|0|48|202|160|1|1|107|62|31|8|255|11|12|45|24|0|0|26|28|28|28|28|28|28|28|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|211|

#### WRITE_LOCK1
0 WRITE LOCK OFF, 31 WRITE LOCK ON

#### WRITE_LOCK2
0 WRITE LOCK OFF, 255 WRITE LOCK ON

#### HVAC_MODE

| BIT 7 | BIT 6  | BIT 5 | BIT 4 | BIT 3 | BIT 2 |  BIT 1| BIT 0 |
|--|--|--|--|--|--|--|--|
| | HEAT MODE |  |  | COOL MODE | AUTO MODE |  |  |

#### CYCLE ENABLE

| BIT 7 | BIT 6  | BIT 5 | BIT 4 | BIT 3 | BIT 2 |  BIT 1| BIT 0 |
|--|--|--|--|--|--|--|--|
|? | ? | ? | ? | ? | DHW EN |CYCLE2 EN| CYCLE1 EN |

#### ROOM ENABLE

| BIT 7 | BIT 6  | BIT 5 | BIT 4 | BIT 3 | BIT 2 |  BIT 1| BIT 0 |
|--|--|--|--|--|--|--|--|
| C2 ROOM4 | C1 ROOM4 | C2 ROOM3 | C1 ROOM3 | C2 ROOM2 | C1 ROOM2 | C2 ROOM1 | C1 ROOM1 |


## ADDRESS 146
Messages coming from 146 seems to be associated with machine operation parameters that could be stored in the INDOOR UNIT. This is the common header:

|SRC | CTRL | LEN | DEV_ID | - | DEV_ID | - | OP | - | 
|--|--|--|--|--|--|--|--|--|
|146|0| xx |1|1|1|0| 99 |62| 

**OP** is set to **99** when the message is generated by a single or multiple parameters update; it is set to **97** when it provides a status update in reply to a request from 41.

For example the following message is sent when there is a parameter change made on the master controller:
|SRC | CTRL | LEN | DEV_ID | - | DEV_ID | - | OP | - | PARAMETER ID | SET VALUE | CRC |
|--|--|--|--|--|--|--|--|--|--|--|--|
|146|0|12|1|1|1|0| 99 |62| **x** | **x** | xx |




Multiple parameters can also be concatenated in a message  in the following way: 
|SRC | CTRL | LEN | DEV_ID | - | DEV_ID | - | OP | - | PARAMETER ID 1 | SET VALUE 1 |PARAMETER ID 2 | SET VALUE 2 |PARAMETER ID n | SET VALUE n | CRC |
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|146|0| 10+(n*2) |1|1|1|0| 99 |62| xx | xx |xx| xx |xx | xx | xx |

#### PARAMETERS ID
These are the parameters ID :
| DESCRIPTION |PARAMETER ID |
|--|--|
| WRITE_LOCK1           | 0 |
| **MODE & CIRCUIT ENABLE**              | 1 |
| ECO & OPERATING FLAGS?           | 2 |
| **CYCLE1 WATER SETPOINT** | 3 |
| **CYCLE2 WATER SETPOINT** | 4 |
| **DHW SETPOINT**      | 5 |
| **POOL SETPOINT**     | 6 |
| **ERROR CODE**     | 7 |
| **CAUSE OF STOPPAGE**     | 8 |
| WRITE_LOCK2     | 9 |
| **CYCLE1 ROOM1 SET TEMP**        | 10 |
| CYCLE1 ROOM2 SET TEMP **?**     | 11 |
| CYCLE1 ROOM3 SET TEMP **?**     | 12 |
| CYCLE1 ROOM4 SET TEMP **?**     | 13 |
| CYCLE2 ROOM1 SET TEMP **?**     | 14 |
| CYCLE2 ROOM2 SET TEMP  **?**   | 15 |
| CYCLE2 ROOM3 SET TEMP **?**    | 16 |
| CYCLE2 ROOM4 SET TEMP **?**    | 17 |
| **ROOM ENABLE**       | 18 |
| **ROOM ECO MODE?**       | 19 |
| EQUIPMENT & ENABLE FLAG           | 20 |
| **PUMP STATUS**  | 21 |
| OPERATION FLAGS        | 22 |
| OPERATION REQUESTS     | 23 |
| CYCLE1 OTC ADJUSTMENT  | 24 |
| CYCLE2 OTC ADJUSTMENT  | 25 |

#### MODE

| BIT 7 | BIT 6  | BIT 5 | BIT 4 | BIT 3 | BIT 2 |  BIT 1| BIT 0 |
|--|--|--|--|--|--|--|--|
| | HEAT MODE |  |  | COOL MODE | AUTO MODE | CYCLE 2 ENABLE | CYCLE1 ENABLE |

This parameter sets the working mode of the unit: HEAT / COOL / AUTO. Only one of the 3 mode can be active at a time.


#### CYCLE MODE: 16 (CYCLE1 ECO MODE OFF),17 (CYCLE1 ECO MODE ON)

| BIT 7 | BIT 6  | BIT 5 | BIT 4 | BIT 3 | BIT 2 |  BIT 1| BIT 0 |
|--|--|--|--|--|--|--|--|
|? | ? | ? |  PUMP ENABLE ? | ? | ? |CYCLE2 ECO MODE| CYCLE1 ECO MODE |

#### EQUIPMENT & ENABLE FLAG
| BIT 7 | BIT 6  | BIT 5 | BIT 4 | BIT 3 | BIT 2 |  BIT 1| BIT 0 |
|--|--|--|--|--|--|--|--|
| DHW ENABLED | POOL ENABLED | 0 | AUX STATE? | DHW RESISTOR? | ? | ? | SOLAR ACTIVITY? |

#### PUMP STATUS
0 PUMP OFF, 128 PUMP RUNNING

#### WATERPUMP CONFIG? :  SEEN VALUES: 32,128,160,192,224

192 ->(HEAT MODE SELECTED)

|BIT 7 |BIT 6 |BIT 5 |BIT 4 |BIT 3 |BIT 2 |BIT 1 |BIT 0 |
|--|--|--|--|--|--|--|--|
| WP ECO MODE HEAT | WP ECO MODE COOL  | 1 | 0 | 0 | 0 | 0 | 0 |


#### OPERATION FLAGS 1 (TO BE CONFIRMED)

| BIT 7 | BIT 6  | BIT 5 | BIT 4 | BIT 3 | BIT 2 |  BIT 1| BIT 0 |
|--|--|--|--|--|--|--|--|
| |  | COOLING MODE? | DEFROST ACTIVE | DHW BOOST ACTIVE | ? | ? | ? |


#### OPERATION REQUESTS (TO BE CONFIRMED)

| BIT 7 | BIT 6  | BIT 5 | BIT 4 | BIT 3 | BIT 2 |  BIT 1| BIT 0 |
|--|--|--|--|--|--|--|--|
| |  |  |  | ANTI-LEGIONELLA REQUEST | DHW BOOST REQUEST | NIGHT MODE REQUEST | QUIET MODE REQUEST |


#### STATUS UPDATE MESSAGE

This status update message is requested periodically from 41. **OP** is now set to **97**

The parameter are in the same order as the table above: 1) MODE, 2)PUMP, 3) WATER SET TEMP, ETC ..
|SRC | CTRL | LEN | DEV_ID | - | DEV_ID | | OP | - | | MODE | CYCLE MODE | WATER SET TEMP CYCLE1 | WATER SET TEMP CYCLE2 | DHW SET TEMP | POOL SET TEMP | ERROR CODE | | | CYCLE1 ROOM1 SET TEMP | CYCLE2 ROOM1 SET TEMP| CYCLE1 ROOM2 SET TEMP | CYCLE2 ROOM2 SET TEMP | CYCLE1 ROOM3 SET TEMP| CYCLE2 ROOM3 SET TEMP| CYCLE1 ROOM4 SET TEMP | CYCLE2 ROOM4 SET TEMP | ROOM ENABLE | | DHW CONFIG | PUMP STATUS | WATERPUMP CONFIG | | | | | | |  | |  |  | | | | | | CRC | 
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|146|0|48|1|1|1|0|97|62|0|8|0| **11** |12|45|24|0|0|0|26|28|28|28|28|28|28|28|0|0|0|0|160|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|242|

#### EXAMPLES
These are some example messages

This is sent when the MASTER CONTROLLER POOL water set temp is changed to 27°C :
|SRC | CTRL | LEN | DEV_ID | - | DEV_ID | | | | POOL WATER TEMP | SET TEMP | CRC |
|--|--|--|--|--|--|--|--|--|--|--|--|
|146|0|12|1|1|1|0| 99 |62| **6** | **27** |77| 

This is sent when HEAT MODE is selected on MASTER CONTROLLER:
|SRC | CTRL | LEN | DEV_ID | - | DEV_ID | | | | | MODE ?  |  | |  | | |  | | | | | | | | | | |  | | CRC |
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|146|0|30|1|1|1|0|99|62|1| **64** |3|20|4|20|11|22|12|22|13|22|14|22|15|22|16|22|17|22|24|

|SRC | CTRL | LEN | DEV_ID | - | DEV_ID | | | | | | CRC |
|--|--|--|--|--|--|--|--|--|--|--|--|
|146|0|12|1|1|1|0|99|62|22|128|198|

This is sent when COOL MODE is selected on MASTER CONTROLLER:
|SRC | CTRL | LEN | DEV_ID | - | DEV_ID | | | | | MODE ?  |  | |  | | |  | | | | | | | | | | |  | | CRC |
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|146|0|30|1|1|1|0|99|62|1| **8** |3|13|4|16|11|28|12|28|13|28|14|28|15|28|16|28|17|28|71|

|SRC | CTRL | LEN | DEV_ID | - | DEV_ID | | | | | | CRC |
|--|--|--|--|--|--|--|--|--|--|--|--|
|146|0|12|1|1|1|0|99|62|22|160|230|

This is sent when AUTO MODE is selected on MASTER CONTROLLER:
|SRC | CTRL | LEN | DEV_ID | - | DEV_ID | | | | |  MODE ? |  | |  | | |  | | | | | | | | | |  | CRC |
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|146|0|28|1|1|1|0|99|62|1| **4** |3|28|11|0|12|0|13|0|14|0|15|0|16|0|17|0|80|

This is sent when a configuration parameter is modified on MASTER CONTROLLER:
|SRC | CTRL | LEN | DEV_ID | - | DEV_ID | | OP | - | |  |   |  |  |  |  |  | | |  | |  |  | | || MIN WATER SUPPLY TEMP HEAT CYCLE1 | MAX WATER SUPPLY TEMP HEAT CYCLE1 | | | MIN WATER SUPPLY T HEAT CYCLE2 | MAX WATER SUPPLY TEMP HEAT CYCLE2 | |  |  | | | | | | CRC | 
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|146|0|41|9|1|9|0|101|16|32|16|32|16|32|16|32|16|32|16|32|16|32|16|32|6|22|20|45|12|22|23|47|40|45|24|33|0|0|0|0|122|

#### UNKNOWN MESSAGE
This message appears very rarely:

|146|0|34|9|1|9|0|100|153|120|182|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|16|

This message apperead when CYCLE2 was enabled on the master controller under Space Heating. Cycle 2 was not configured before. OP 96 could be used when there is a configuration update.
|146|0|43|9|1|9|0|96|62|0|0|73|119|185|131|9|0|0|16|2|192|1|0|24|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|178|


### ADDRESS 50
| SRC | CTRL |LEN | DEV_ID | - | DEV_ID | - | - | CRC |
|--|--|--|--|--|--|--|--|--|
|50|0|9|1|1|1|0|240|248|

| SRC | CTRL |LEN | DEV_ID | - | DEV_ID | - | - | CRC |
|--|--|--|--|--|--|--|--|--|
|50|0|9|1|1|1|255|241|6|


|SRC | CTRL | LEN | DEV_ID |- | DEV_ID |- |- | CAPACITY(HP) | IDU MODE | IDU CONFIGURATION | WATER SET TEMP | ? | IDU GAS TEMPERATURE |- | IDU LIQUID TEMPERATURE | ~~WATER OUT PHEX TEMP~~ NOT SURE | WATER INLET TEMP | | | | | | | | |  | CRC |
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|50|0|28|1|1|1|0|255|24|32| *0* |22|24| **16** |129|20| **11** |12|0|0|22|0|62|0|6|0|2|122|

#### CAPACITY
16: 2HP
20: 2.5HP
24: 3HP
28: 4HP
32: 5HP
40: 6HP
48: 7HP


#### IDU MODE
9: COOL - C1 ?,

32: HEATPUMP OFF/ STBY ?,

65: HEAT - C1 & C2 & DHW ?,

MODE is 32 when CYCLE 1 is OFF, when COOL MODE on CYCLE1 is enabled it changes to 9.

#### IDU CONFIGURATION
IDU CONFIGURATION becomes 1 when cooling is enabled. Change to 17 when water pump is running. <- **EDIT: NOT 100% SURE** (PUMP SEEMS TO RUN EVEN WHEN PUMP=1 , MAYBE 1->CYCLE 1 ENABLED AND 17-> CYCLE1&ROOM1 ENABLED)
WATER SET TEMP IS SET WHEN CYCLE 1 IS ENABLED

|SRC | CTRL | LEN | DEV_ID | - | DEV_ID | - | - | WATER OUT TEMP | TWO2 | TWO3 | WATER SET TEMP HEAT ? | | | WATER SET TEMP COLD ?| | AMBIENT TEMP (SIMILAR VALUE) |  | REQUESTED PUMP PWM | | FLOW ?| | | | | | | | | ? | | CRC | 
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|50|0|32|1|1|1|0|159|30|129|129|20|60|0|7|129|30|26|100|3|0|0|0|0|0|0|0|0|0|2|0|111|

AMBIENT TEMP -> **COULD BE TEMP SENSOR INSIDE INDOOR UNIT REPORTING A SIMILAR VALUE TO OUTDOOR AMBIENT TEMP**
REQUESTED PUMP PWM -> I THINK IT IS REQUESTED PWM BECAUSE WHEN VALUE IS 100 (PWM 100 MEANS OFF) SOMETIME THE PUMP IS STILL ON
?->CYCLE1 HEAT ON : 4 CYCLE 1 HEAT OFF: 0, CYCLE 1 COOL ON: 6, CYCLE 1 COOL OFF: 2

### ADDRESS 35

|SRC | CTRL | LEN | DEV_ID | | DEV_ID | | | | CRC |
|--|--|--|--|--|--|--|--|--|--|
|35|0|10|1|0|1|255|15|20|238|

|SRC | CTRL | LEN | DEV_ID | | DEV_ID | | | | | | |  | CRC |
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|35|0|14|1|0|1|1|254|16|32|16|32|0|241|

|SRC | CTRL | LEN | DEV_ID | | DEV_ID | | | | OUTDOOR TEMP | | EVAP GAS TEMP | | DISCHARGER TEMPERATURE | | ~~TEMP~~ | | FREQUENCY | CURRENT | EVO% | | | | | | |  | CRC |
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|35|0|28|1|0|1|255|242|3|22|128| **25** |0| **51** |128| **17** |110|0|0|0|41|41|1|3|241|208|0|114|



|SRC | CTRL | LEN | DEV_ID | | DEV_ID | | | *BYTE_H | *BYTE_L |*DEFROST(BIT3) | *ALARM CODE | *CAUSE OF STOPPAGE | | | | *CAPACITY?| OUTDOOR TEMP | | EVAP GAS TEMP | | DISCHARGER TEMPERATURE |  | ~~TEMP~~ | | FREQUENCY | CURRENT | EVO% | | | | | | | | CRC | 
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|35|0|36|1|0|1|1|255|0|40|32|0|0|0|2|0|3|20|128| **22** |0| **42** |128| **14**| 100|0|0|0|41|41|1|3|241|208|0|178|

Message similar to the previous one with added 8 byte.

|35|240|8|9|224|9|255|231| -> SENT WHEN THERE IS NO COMMUNICATION WITH OUDOOR UNIT ? LOOKS LIKE A DISCOVERY MESSAGE

|35|0|43|9|0|9|255|148|153|33|35|99|153|33|35|0|0|153|25|52|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|151|

### ADDRESS 47

Unit 47 seems to send only this request that 242 replies to

|SRC | CTRL | LEN | - | CTRL_ID | DEV_ID | ? | ? | ? | CRC |
|--|--|--|--|--|--|--|--|--|--|
|47|0|10|202|160|1|1|108|0|12|

### ADDRESS 57

This message is seen during device discovery

|SRC | CTRL | LEN | - | CTRL_ID | ? | ? | ? | ? | CRC |
|--|--|--|--|--|--|--|--|--|--|
|57|3|10|202|160|255|255|0|0|99|

### ADDRESS 63 
Unit 63 seems to only send request that 243 replies to. No other messages are captured at this time.

|SRC | CTRL |LEN | - | CTRL_ID | DEV_ID | ? | ? |CRC |
|--|--|--|--|--|--|--|--|--|
|63|1|9|202|160|1|0|0|99|

|SRC | CTRL |LEN | - | CTRL_ID | DEV_ID | ? | ? |CRC |
|--|--|--|--|--|--|--|--|--|
|63|1|9|202|160|1|0|1|98|

### ADDRESS 242

|SRC | CTRL | LEN | DEV_ID | - | DEV_ID | - | - | - | | WATER TEMP | TOW2 TEMP | TOW3 TEMP | CYCLE1 ROOM1 TEMP | CYCLE1 ROOM2 TEMP | CYCLE1 ROOM3 TEMP | CYCLE1 ROOM4 TEMP | CYCLE2 ROOM1 TEMP | CYCLE2 ROOM2 TEMP | CYCLE2 ROOM3 TEMP | CYCLE2 ROOM4 TEMP | CYCLE1 ROOM1 SET TEMP | CYCLE1 ROOM2 SET TEMP | CYCLE1 ROOM3 SET TEMP | CYCLE1 ROOM4 SET TEMP | CYCLE2 ROOM1 SET TEMP | CYCLE2 ROOM2 SET TEMP | CYCLE2 ROOM3 SET TEMP | CYCLE2 ROOM4 SET TEMP | *TARGET TEMP HEAT| *TARGET TEMP DHW | *TARGET TEMP POOL |*TARGET TEMP COOL |  |  | DHW TEMP | *TSWP(POOL TEMP) | *TA_AO(AUXILIARY OUTDOOR TEMP) | WATER PUMP SPEED(PWM) | *MIXER VALVE POSITION? | WATER FLOW (1 digit) | UNKNOWN1 | UNKNONWN2 | UNKNOWN3 | | ? | ? | CRC | 
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|242|0|48|1|1|1|1|108|62|0| **7** |129|129|27|0|0|0|0|0|0|0|22|0|0|0|0|0|0|0|20|60|50|20|24|12|129|129|0| **14** |3| **14** |0|24|2|4|1|1|111|

NOTE: UNKNOWN1 ADN UNKNOWN3 CHANGE WHEN THE SYSTEM SWITCH FROM HEATING TOOM TO DHW PRODUCTION:
UNKNWON1 8->136
UNKNOWN3 6->0
UNKNWON2 VALUE IS 4, WHEN ENDING DHW PHASE SWITCH FEW TIMES BETWEEN 4 AND 6



### ADDRESS 243
Unit 243 seems to reply to 63 requests.
|SRC | CTRL | LEN | DEV_ID  | - | - | - | OP | | | | | | | | | | | FREQUENCY | | TARGET FREQUENCY | | OUTDOOR TEMP | | | | | | | DISCHARGER TEMP | | | | | | | | |  | | FREQUENCY | | | EVAP GAS TEMP | | | | CRC | 
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|243|1|48|1|0|0|255|192|6|0|0|2|0|0|0|0|0|0|0|0|0|64|30|17|159|0|0|60|20|30|0|1|30|0|145|0|0|0|0|34|0|24|0|29|0|0|0|68|

|SRC | CTRL | LEN | DEV_ID | - | - | - | OP | | | | | | | | FREQUENCY |  | | | | | | | | | | | |  | WATER PUMP SPEED? | | | | | | | | |  | |  | WATER FLOW? | | | | | | CRC | 
|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
|243|1|48|1|0|0|255|193|6|0|0|0|0|26|0|0|0|0|7|0|0|0|129|0|0|0|29|0|0|100|29|0|0|0|0|3|129|0|0|0|0|0|129|0|0|0|0|243|
