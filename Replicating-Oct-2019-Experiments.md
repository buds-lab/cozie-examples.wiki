* Number of participants: 30
* Number of Fitbits: 15
* Fitbit Model: 14 Versa, 1 Versa-Lite
* Date: October 2019
* Experiment Length: 2 weeks per participant. 2 rounds. 1 month overall

# Setting up fitbits

There are two strategies to set up the fitbits

#### 1. You set up 15 organisational accounts and hand out the fitbits to the particpants. The participants then sign into the organisational accounts with their personal cellphones on the fitbit app. This is what we did

Pros
* The watches can be all set up in advance, and all the participant must do is sign into the fitbit app with the organisational credentials, and then pair

Cons
* iOS13 was having some issues which Fitbit hadn't solved at the time of the experiment. This may now be solved


#### 2. You let the research participant set up the fitbit to their personal account

Pros:
* You don't need to set anything up in advance

Cons
* It can take some time to set up the fitbit (15min with the Versa, and up to an hour with versa-lite). This can take away time from the participants, and if there are issues, you will need to be there the whole time to debug. 


#### Once this is decided, see the [[Cozie Documentation]] for setting up cozie, and recommendations on what devices to buy

# Additional Sensor Integration

## Mbient Labs MetaTracker
We integrated an [mbient lab](https://mbientlab.com/) metatracker into the watch strap through a custom 3d printed case. 

### 3d printed case
The 3d printed case can be at this link: [3d Print Case](https://a360.co/2LOojR5)
We recommend using a flexible polymer for the case, and a hard PLA polymer for the lid. 

### Configuring

We recommend configuring the metatracker with the metabase app from mbient. csv files can be automatically processed with the code in the `mbient` directory in this repo

### Pros and Cons
Pros: Reliable when used via the cellphone. The battery lasted about a month when logging just temperature data at 1min intervals

Cons: Very buggy when attempting to automate the data collection and synchronisation. 

## Budslab Strapack

Coming Soon - A custom watch strap for fitbit with integrated environmental sensors

# Additional Localisation Service Integration

Fitbit comes with its own GPS. It is however too weak to work effectively indoors. High-quality indoor localisation was a requirement for us in order to map feedback to specific rooms, on specific floors. Steerpath was the chosen solution.

## Steerpath
 We used [Steerpath](https://steerpath.com/) for indoor positioning. 

Cost: Approximately 6000€ to for a approximately 100 bluetooth beacons which was sufficient to map the SDE4 building (6 stories 8500 sqm floor area). This cost includes the beacons and the Steerpath backend.

We then developed an iPhone and Android application known as Yak, which interfaces with the beacons and submits location data to our cloud database. This location data is then merged with the cozie data via the timestamp, and anonymous user-id

## Location Integration in Cozie
If the number of possible locations where the users work is limited, e.g. less than 5 possible locations, then this can easily be integrated as a question on cozie itself. Please post an issue request to request such a question.
https://github.com/buds-lab/cozie-examples/issues

## FollowMe
If Steerpath is too expensive, and multiple possible buildings exist then 
[Follow Me](https://www.followmee.com/) may be a solution

Follow me is a GPS tracking application for smartphones. As the cellphone GPS is much more powerful than the fitbit GPS, it can be used to get a good indication of what building the occupant may be in. This is a cheap alternative to the more expensive Steerpath solution






