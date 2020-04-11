* Number of participants: 30
* Number of Fitbits: 15 + 2 spare
* Fitbit Model: 14 Versa, 1 Versa-Lite
* Date: October 2019
* Experiment Length: 2 weeks per participant. 2 rounds. 1 month overall

## Information About this Guide:
You will need access to the cresh experiments google folder on google drive https://drive.google.com/drive/u/3/folders/10b5dOyOM6XWmEgC7CQ9_8zkRJ9pEk5bT

You will need access to the following budslab repos
* Fitbit Hotorcold App (the cozie repo): https://github.com/buds-lab/fitbit-hotorcold-app
* Yak: https://github.com/buds-lab/Yak
* mbient: https://github.com/buds-lab/mbient-sensors
* telegram-bot: https://github.com/buds-lab/telegram-bot
* cresh-data-crunch: https://github.com/buds-lab/cresh-data-crunch

You will not need access to these repos for this guide, but are included in the experiment
* cozie-gateway (API and Lambda functions for cozie): https://github.com/buds-lab/cozie-gateway
* buddy-backend (senSING data gatherer): https://github.com/buds-lab/buddy-backend


# Fitbit - Cozie

## Setting up fitbits

- 17 organisational fitbit accounts where made which can be found here. You will need to login with your budslab account https://docs.google.com/spreadsheets/d/1W4LGYT9Hwa3uXOt4RPhDFWgwUeWdTCBLWW8ZH98-NmA/edit#gid=1732236810 

- Ensure that each fitbit is pre-linked to the corresponding fitbit account so that once the participant logs into the fitbit account, the watch should be linked automatically

- Fitbits were previously factory reset, update to the latest firmware and then logged in with the above organisational ID

## Recruiting Participants

- Participants where recruited using this google form. This was done through word of mouth using student researchers, interns, and classes that Clayton runs. You could also walk around the SDE4 in theory and recruit people
https://docs.google.com/forms/d/1IACLI7MJnE_Rr-m3tlXFH9VhF-vwVuW8wI7lgvXsLow/edit?ts=5da97988

- Participants where then selected, and a confirmation form was sent to confirm their recruitment where they can also select their onboarding day
https://docs.google.com/forms/u/3/d/1xGPM82kfTTMUdDhS6bBvILKH__-B36yGgHR44sjCA58/edit?usp=drive_web

The following email was drafted 
```
Dear Experiment Participant

Thank you for registering to be part of the human comfort study in the SDE4. We have tentatively registered you for the first batch. 

Please note the change in the experimental dates:
Start Date: Monday 7th October
End Date: Friday 18th October

Please fill out this form by Thursday 26th September to confirm your participation. If you can't participate, then reply to this email as soon as possible.

https://docs.google.com/forms/d/e/1FAIpQLScCccW15_lpybwocEjMZEiWEwVg5nJgqsGV6fmGd0udT3bpSQ/viewform
Onboarding: Onboarding will occur at the budslab office SDE2, level 2 Materials Lab. See attached map below. Please indicate your time in the google form. If you get lost, you can contact us via the following methods
PJ: Whatsapp: +41789444221
PJ: Call: 8104 1242
Yi Ting Whatsapp/Text: 8876 8965
Please carefully read the following documentation, which contains information about the experiment, and what apps to download before the onboarding. 
https://docs.google.com/document/d/1-x4oqS7GzFcfeqGDHe4McRBfb7pyhle_grSEpIXS4Ig/edit
See the FAQ below, and if you have further questions, feel free to ask them via email.
Kind Regards
PJ and Yi Ting
```

- Participants often needed to be chased via text message as they don't seem to check their emails.

- Once 15 had signed up, 15 telegram groups where created including the participant, Yi Ting and PJ. A global telegram group was also created which includes all the participants. Communication from this moment onwards was conducted via telegram. Email seems to be ineffective in this day and age with regard to participant communication. 

- The following message was sent to the main group
```
Hi All. You have registered for the experiments starting next week. This global group will be used to send various information that you will need via your cellphone. To avoid spamming the group, I will also create individual groups labeled “creshXX”. Please use the individual groups to report problems, or issues, or if you have any further questions.
Important note when installing apps. When prompted, please allow permissions to location, Bluetooth and background modes.
Specifically for iOS users: Please update to iOS13 and ensure that you have the latest Fitbit app.
This will save us a lot of time
[Photo of directions to the building materials lab https://drive.google.com/file/d/1RPsiX488LTwvggw_itlJP1I0ckrx8BWX/view?usp=sharing]
Here is a map of the directions to the Building Materials Lab where you will be doing the onboarding
eyJhbGciOiJSUzI1NiJ9.eyJpYXQ6IjoxNTUyMzk2NDk1LCJqdGkiOiI2NDU4OGM5Zi1lYTA4LTQ5NGMtYjgwMi04N2ZmNzcyNjg3YzAiLCJzY29wZXMiOiJ2Mi1lYWY2ODc3OC05ZGEzLTRhNWUtYWQ4NC05ZDUwNDNhMDQ4YWYtcHVibGlzaGVkOnIiLCJzdWIiOiJ2Mi1lYWY2ODc3OC05ZGEzLTRhNWUtYWQ4NC05ZDUwNDNhMDQ4YWYifQ.lWGDm-gZda54YItEtzZEuxv8vVy24FfRBzY25sWyqPtA3J3vBFCTz1E-8bam1-WAR2MEkGRRNCfyV1ZQ1NHU3i2mDDLi2NcogGm3ESO1kcXmwj-LiyWUHN3e0IZji0CRCtHHIS6Z4uavQPGpNXzOFq2yX40KoGQuvupHxqFarCb4XGpYiiws3H08cIIaoC70dKNCGthnWajBvXjhENXSG4QzoUutj8TV3OEaohFx2xfS_i7jBYxnauhB86GduVNkCjvXwM5bhknrf6OgFrHMXhaaf2nk82GSElM8y0nGQ2Y7G9KqhCyU2_8ifzeqqno8gvWQiedGLm0uTpL0bZMeNg
Ignore that key for now, you will need it during the onboarding if you are an android user
Most importantly for now. Make sure that you have read the participant instructions if you haven't done so yet https://docs.google.com/document/d/1-x4oqS7GzFcfeqGDHe4McRBfb7pyhle_grSEpIXS4Ig/edit

```

- Create dashboards for all participants like this https://heavy-ca0b68b3.influxcloud.net/sources/0/dashboards/16?lower=now%28%29%20-%201h

## Day Before Onboarding

- Check that all fitbits and mbients are fully charged
- Start logging data for mbients on the Metabase Application
- Ensure that each fitbit watch is fitted with a mbient enclosed in the case with a cover
- Print 15 copies of the IRB/Consent Form
- Print 3 copies of the software installation sheet https://docs.google.com/document/d/1qR1KQnW4x6X-6v5I9j38Bpsa7GqHzheBEO6tLF3pwmA/edit
- Print 3 copies of the participant instructions https://docs.google.com/document/d/1-x4oqS7GzFcfeqGDHe4McRBfb7pyhle_grSEpIXS4Ig/edit
- Print 1 copy of the onboarding checklist as a reference https://docs.google.com/document/d/19OTwJ9c9O3c_s0ysH2x9xfDqaSDS-eI4/edit?dls=true
- Print 1 copy of the checklist https://docs.google.com/spreadsheets/d/1KkVS78SjFPVSk1az89LRtwhUKyj5_S7mfX1hqMVIEnM/edit#gid=1386834576
- Keep the fitbits powered off


## Onboarding Day
* Time taken per onboard: 30min to 1 hour.

Note: Do not onboard more than 3 participants at a time. The most time efficient strategy is to onboard in groups of 2-3 with 45min in between groups

Participants are onboarded in the following order
1. They are given the app download sheet to download the apps. Be sure to let them know that they must allow access to all phone services (bluetooth, location, background use)
2. First set up Yak/Steerpath app. Check that the data is flowing into Influx dashboard. Also check if the data flows when the app is running in the background. Inform the participant that Yak only works in the foreground. Meaning that if the screen is locked then no data is being collected. Also inform android users that they need to see the `y` in the top left hand corner of the screen which should appear every 10 seconds.
3. Go to settings and ensure that Yak and Fitbit are not being battery optimised (Android) and allowed to run in background (iOS). Set iOS phone to never lock
4. Tell participants to read the participant instruction form while you set up the fitbits for them. Open the fitbit app, login to the budslab account, power on the fitbit, try sync to refresh. If you have 3 participants you will have to get them to do this themselves. Sometimes the fitbit will fail to find the device. In which case I recommend the debugging steps below
5. Ask the participant to log a data point and let them know that the comfy button on the top is also a button. Tell them to give the data based on their own feelings, for example if someones talking quietly in the background and it's annoying you, click prefer quieter. Check if this comes into influx (will take about 20 seconds). Use this moment to explain that the `q` at the bottom left corner means that the data is stuck in the watch and needs to be synced to the phone. Also explain how the data merges with steerpath data to create an SDE4 data point. 
5. Tell the the participant to find the bot `cresh alerts` on telegram and push or type `/start`. This will kill the bot, unfortunately. You will need to 
* ssh into the bot `ssh -i "influxDB_dataInjection.pem" ubuntu@ec2-54-169-153-174.ap-southeast-1.compute.amazonaws.com`, 
* `cd` to the `telegram bot` folder
* Go to https://api.telegram.org/bot937765244:AAFgithJzjk-M1ouKmE6z5T15znJSq47jB0/getUpdates?offset=0 and find the `user_id` not the `message id`
* `nano chat_ids.csv` to modify and input the `chat_id` with the corresponding cresh
* Restart the dead bot with `screen python3.7 telegram-bot.py`
* push `ctr + a + d` to exit
* tell the user to text their cresh id to the bot, eg `cresh11`. They should get a message in about 30 seconds with their status update.
6.  Check the Yak data. Is it still coming in, in the background. If not, sort it out. If its not possible, then the user must have the yak app on when logging data
7. Tell the participant to read and sign the IRB form if they agree to it
8. Tell the participant to fill out the onboarding survey https://docs.google.com/forms/u/3/d/1oJUkF2gtUiTpYb4JMP5EkZKItjLCDhVNn1yVIfw8XQc/edit?usp=drive_web
9. Check the checklist https://docs.google.com/spreadsheets/d/1KkVS78SjFPVSk1az89LRtwhUKyj5_S7mfX1hqMVIEnM/edit#gid=1386834576
10. Check that the mbient is logging data

## During Experiment
Every morning PJ would check the senSING dashboard to ensure that sensors where not unplugged or damaged https://heavy-ca0b68b3.influxcloud.net/sources/0/dashboards/20?lower=now%28%29%20-%202d

Aside from that, I would deal with adhoc questions from the participants.

## To prepare before Offboarding

* Gift Vouchers
* Form to acknowledge receiving the gift vouchers https://drive.google.com/file/d/1Z6Y7JQ9J9qFwv_kGEUBc2K-p-xo-oLbU/view?usp=sharing

## Offboarding

1. Check the data using the `user_progress.py` script https://github.com/buds-lab/cresh-data-crunch/tree/master/userStatus
2. If they pass, get the gift vouchers, and tell them to fill out the end of experiment survey https://docs.google.com/forms/d/1yXM2svdeKDs9lhN56LTg5fafDhxZlfEhYzb_c6WyxkE/edit
3. While they are filling out the survey, download the mbient data, double check `mbientInventory.csv` https://github.com/buds-lab/mbient-sensors/tree/master/metabase/processing and then push the data to influx using `writeInflux.py`
4. Check the battery of the mbient, and put it to charge
5. Get the user to sign the completion survey https://docs.google.com/document/d/1Z6Y7JQ9J9qFwv_kGEUBc2K-p-xo-oLbU/edit?dls=true
6. Get the user to sign that they have recieved the $100 Voucher https://docs.google.com/document/d/1Z6Y7JQ9J9qFwv_kGEUBc2K-p-xo-oLbU/edit?dls=true



# Mbient Sensor Integration

## Mbient Labs MetaTracker
We integrated an [mbient lab](https://mbientlab.com/) metatracker into the watch strap through a custom 3d printed case. 

### 3d printed case
The 3d printed case can be at this link: [3d Print Case](https://a360.co/2LOojR5)
We recommend using a flexible polymer for the case, and a hard PLA polymer for the lid. 

### Configuring

The metatracker was configured with the metabase phone app from mbient. csv files can be automatically processed with the code in the `mbient` directory in this repo https://github.com/buds-lab/mbient-sensors/tree/master/metabase/processing

It is important to check that the mbientInventory.csv in the repo is up to date with the latest experimental participants



# Steerpath

 We used [Steerpath](https://steerpath.com/) for indoor positioning. 

## Set Up

Cost: Approximately 6000€ to for a approximately 100 bluetooth beacons which was sufficient to map the SDE4 building (6 stories 8500 sqm floor area). This cost includes the beacons and the Steerpath backend.

The beacons were manually deployed by PJ. It took approximately one week to deploy all 100 beacons. 

We then developed an iPhone and Android application known as Yak, which interfaces with the beacons and submits location data to our cloud database. This location data is then merged with the cozie data via the timestamp, and anonymous user-id
https://github.com/buds-lab/Yak

The application is still in an Alpha stage and has the following issues
* It does not work in the back end when the screen is turned off
* On iOS there has been no responsive design so it looks terrible on any device that is not iPhone 6
* On Android the app has not been designed from scratch, so it is just a modification of the existing Steerpath App. There is a multi-stage onboarding process which could be made to be more efficient

## Installing Yak

### iOS
As Yak is an Alpha stage app, it can be deployed using Test Flight (it's like an app store for apps that are in development). In order to use this, you need an apple developers licence (costs about $150SG), and an apple computer. Through xcode, you can push the application to App Store Connect, which then needs to be reviewed by Apple (can take 2 days). Once you pass the review, the app can be installed via a link.

### Android
Yak is available on the google play store for download. 

## Changes to the API key for iOS

If the API key for steerpath changes, then the following line in the code needs to be changed 

https://github.com/buds-lab/Yak/blob/97cccc67c426f1b3b1d28990b58e83bba03b0e6d/IOS/SwiftExamples/SwiftExamples/ViewControllers/PositionViewController.swift#L63

Once this is changed, the code needs to be recompiled, and pushed to the App Store Connect.

# senSING sensors

## Installation

The sensors where manually installed by PJ, Tapeesh and Matias. It took three days to install all the sensors

The buddy backend has a script that queries the senSING API and dumps the data to our influx DB. https://github.com/buds-lab/buddy-backend/tree/master/sensors/sensing

This script runs on the buddy-backend server `ssh -i "influxDB_dataInjection.pem" ubuntu@ec2-54-169-153-174.ap-southeast-1.compute.amazonaws.com`. You will need the .pem file which Matias has

## Adding new sensors

If new sensors are added, then the backend script on the server needs to be modified to accomodate for these sensors. Please modify `sensingInventory.csv`



