# 1 Introduction
Welcome to the **CORTEX project** and thank you for your interest in learning more about it. In this small introduction I will give a short overview over the main purpose this software serves and the main software functionalities.
"CORTEX" is an abbreviation for **"COmputer-aided Registration Tool for EXperiments"**. With CORTEX you offer potential participants a platform for signing up as a testperson for your scientific experiments. CORTEX is designed to assist you in presenting short descriptions of your experiments, offering a timetable where potential participants can choose their best suiting timeslots for participation and with basic E-Mail communication with your participants.

Feature overview:
* Offers an overview of running experiments
* Presents open timeslots for participation
* Provides a signup mechanism for participants
* Administration interface for setting up experiment description, time range, location and associated data
* Room management: In case your institution has multiple rooms for experiments you can configure each room and assign it to experiments
* Automatically calculates timeslots for an experiment, considering room capacities and working hours
* Database of current and past participants who signed up
* Automatically sends a confirmation E-Mail to new participants
* Manually sending E-Mails to one or more participants, for example as an appointment reminder or for rescheduling

# 2 Main screen
When you first visit CORTEX, you will be welcomed with an overview over currently available experiments like the following:
![main screen](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/experiment_overview.png)

The window is divided into three areas:
* Header area with software title for orientation
* Menu bar for navigation
* Main view area for content

# 3 Experiment details
Once you click on an experiment, a detail screen like the following will open:
![experiment details](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/experiment_details.png)

This screen presents all details which you provide in the configuration backend to best describe what exactly you plan, as well as contect details, information about possible rewards to attract more participants, room and location information and a timetable with open timeslots for participation.
Once a participant clicks on one of the timeslots, a short confirmation dialog will pop up, asking the participant to confirm his or her intention to participate in the experiment on the given date and time. Once he or she confirmes, another page will open, presenting privacy and data protection statements, which also has to be accepted by a button click in order to proceed.

# 4 Experiment signup form
After confirming the privacy statement the participant will be asked to enter his personal and contact details in a short form. In the administrator backend, you can choose which data exactly will be asked of the participant here.
Possible fields are:
* name
* gender
* date of birth
* field of study and semester count (for university students)
* address
* telephone number
* cellphone number
* E-Mail address
* reward decision
* question about previous participation
* question about future participation

The form could for example look like this, depending on what data fields you wish to ask of the participant:
![experiment signup form](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/experiment_signup_form.png)
