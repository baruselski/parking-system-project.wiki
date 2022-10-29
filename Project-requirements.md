## 3. Project requirements
### The main practical goals of the project are:
- the opening/closing of the barrier – done by using a servo control mechanism
- displaying of information on the current status of vacant seats – accomplished with two photocells placed in parallel at a certain distance and a 7 segment display. The function will analyse which photocell interrupted first. In this way, we will be able to distinguish between a vehicle entering or leaving, and then set the value on the 7-segment display visible to entering vehicles accordingly
- ensuring safety against the possibility of the barrier hitting an obstacle - executed by one of the photocells from the previous point, which will also act as a safety device
- preventing the free spots counter from increasing in case of a pedestrian passing under an open barrier and two photocells - from the numerical assumptions made below about the speed limit in a given area, it is possible to calculate the theoretical minimum time for which a photocell will be interrupted for an assumed average vehicle length. The result will be a time that can be compared to the photocell interruption time
- the ability to manually change/correct the current number of free places on the display by the administrator - function realised by external interruptions from 3 buttons:
S1 - functional button to activate the button functions of S2 and S3
S2 – increment
S3 – decrement
- a physical set-up of the system model so that it can be tested
### Initial design assumptions*
- Free parking spots: 99
- Barrier opening time(X): 30 seconds
- Hold time of the barrier after interruption of the photocells(Y): 10 seconds
- Speed limit applicable in front of the barrier and throughout the site: 15km/h

_*Assumptions may change, for example due to system optimisation_
