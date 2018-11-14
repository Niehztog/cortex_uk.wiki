# 1 Introduction
Welcome to the **CORTEX project** and thank you for your interest in learning more about it. In this small introduction I will give a short overview over the main purpose this software serves and the main software functionalities.
**"CORTEX"** is an abbreviation for **"COmputer-aided Registration Tool for EXperiments"**. With **CORTEX** you offer potential participants a platform for signing up as a testperson for your scientific experiments. **CORTEX** is designed to assist you in presenting short descriptions of your experiments, offering a timetable where potential participants can choose their best suiting timeslots for participation and with basic E-Mail communication with your participants.

# 2 Feature overview:
* Offers an overview of running experiments
* Presents open timeslots for participation
* Provides a signup mechanism for participants
* Administration interface for setting up experiment description, time range, location and associated data
* Room management: In case your institution has multiple rooms for experiments you can configure each room and assign it to experiments
* Automatically calculates timeslots for an experiment, considering room capacities and working hours
* Database of current and past participants who signed up
* Automatically sends a confirmation E-Mail to new participants
* Manually sending E-Mails to one or more participants, for example as an appointment reminder or for rescheduling

The software is divided into two main parts, a public part which is intended for experiment participants and a hidden part which is only visible to users with a special password, where you can setup and configure experiments and the software behaviour.

# 3 Public pages for participants
## 3.1 Main screen
When you first visit CORTEX, you will be welcomed with an overview over currently available experiments like the following:
![main screen](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/experiment_overview.png)

The window is divided into three areas:
* Header area with software title for orientation
* Menu bar for navigation
* Main view area for content

## 3.2 Experiment details
Once you click on an experiment, a detail screen like the following will open:
![experiment details](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/experiment_details.png)

This screen presents all details of your experiment which you provide in the administration backend, as well as contact details, information about possible rewards to attract more participants, room and location information and a timetable with open timeslots for participation.
Once a participant clicks on one of the timeslots, a short confirmation dialog will pop up, asking the participant to confirm his or her intention to participate in the experiment on the given date and time. Once he or she confirmes, another page will open, presenting privacy and data protection statements, which also has to be accepted by a button click in order to proceed.

## 3.3 Experiment signup form
After confirming the privacy statement the participant will be asked to enter his personal and contact details in a short form. In the administrator backend, you can choose which data exactly will be asked of the participant here.
Possible fields are:
* Name
* Gender
* Date of birth
* Field of study and semester count (for university students)
* Address
* Telephone and cellphone numbers
* E-Mail address
* Reward decision
* Question about previous participation
* Question about future participation

The form could for example look like this, depending on what data fields you wish to ask of the participant:
![experiment signup form](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/experiment_signup_form.png)

Once the participants clicks the "Anmelden" button, a confirmation E-Mail, which also can be designed in the administration backend, will automatically be send to his or her E-Mail address.
His or her jurney through CORTEX is now finished and he or she can happily look forward for experiencing how it feels like to participate in your study.

# 4 Hidden pages for administration
Once you click on the link labeled "Administeration", a dialog box will pop up, asking you for your user credentials. This is the barrier, which prevents random site visitors from viewing the restricted administration backend of **CORTEX**. Once you've entered correct user credentials, the menu bar described in 1) will expand, offering a few more options:
![extended menu bar](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/menu_bar_administration.png)

The menu labeled **"Administration"** offers you options to add, delete and view experiments, configure how and when appointsments are scheduled and shows you a list of participants who already signed up.

The menu labeled **"Versuchspersonen"** offers a table listing all participants who ever signed up with the ability to delete participant entries or to send them an E-Mail. You can either get a complete list over all experiments or a filtered list showing only participants for the selected experiment.

The menu labeled **"Labore"** offers you options to add, delete and view rooms in your institution which are meant for experiments. For each room you can confiure an address, the rooms capacity and working hours.

## 4.1 Managing Experiments 
![add experiment - meta data](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/add_experiment_meta_data.png)

![add experiment - scheduling options (automatic)](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/add_experiment_scheduling_options_automatic.png)

![add experiment - scheduling options (manual)](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/add_experiment_scheduling_options_manual.png)

![add experiment - participant data](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/add_experiment_participant_data.png)

## 4.2 Managing Participants
## 4.3 Managing Rooms