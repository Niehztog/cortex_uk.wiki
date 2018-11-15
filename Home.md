**Table of contents**

1 Introduction

2 Feature overview

3 Public pages for participants

3.1 Main screen

3.2 Experiment details

3.3 Experiment signup form

4 Hidden pages for administration

4.1 Managing experiments

4.1.1 Adding a new experiment

4.1.2 Editing an existing experiment

4.1.3 Managing an experiment's participants

4.1.4 Managing an experiment's timetable

4.2 Managing participants

4.3 Managing rooms

4.3.1 Adding or editing a room

4.3.2 Managing a room's working hours

4.3.3 Viewing all experiments assigned to a room

5 Conclusion


# 1 Introduction
Welcome to the **CORTEX project** and thank you for your interest in learning more about it. In this small introduction I will give a short overview over the main purpose this software serves and the main software functionalities.
**"CORTEX"** is an abbreviation for **"COmputer-aided Registration Tool for EXperiments"**. With **CORTEX** you offer potential participants a platform for signing up as a testperson for your scientific experiments. **CORTEX** is designed to assist you in presenting short descriptions of your experiments, offering a timetable where potential participants can choose their best suiting timeslots for participation and with basic E-Mail communication with your participants.

# 2 Feature overview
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

Once the participants clicks the _"Anmelden"_ button, a confirmation E-Mail, which also can be designed in the administration backend, will automatically be send to his or her E-Mail address.
His or her jurney through CORTEX is now finished and he or she can happily look forward for experiencing how it feels like to participate in your study.

# 4 Hidden pages for administration
Once you click on the link labeled _"Administration"_, a dialog box will pop up, asking you for your user credentials. This is the barrier, which prevents random site visitors from viewing the restricted administration backend of **CORTEX**. Once you've entered correct user credentials, the menu bar described in 1) will expand, offering a few more options:

![extended menu bar](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/menu_bar_administration.png)

The menu labeled _**"Administration"**_ offers you options to add, delete and view experiments, configure how and when appointsments are scheduled and shows you a list of participants who already signed up.

The menu labeled _**"Versuchspersonen"**_ offers a table listing all participants who ever signed up with the ability to delete participant entries or to send them an E-Mail. You can either get a complete list over all experiments or a filtered list showing only participants for the selected experiment.

The menu labeled _**"Labore"**_ offers you options to add, delete and view rooms in your institution which are meant for experiments. For each room you can confiure an address, the rooms capacity and working hours.

## 4.1 Managing experiments 
In order to create, edit or delete an experiment, hover your mouse cursor over the menu entry _"Administration"_. The menu will have entries for editing existing experiments on top, and one option for creating a new experiment labeled _"Experiment hinzufügen"_ on the bottom.

### 4.1.1 Adding a new experiment
If you click on _"Experiment hinzufügen"_, a form for specification of experiment details is displayed. The form consists of three main parts:
* Experiment meta data
* Scheduling options
* Data fields to request from participants upon signup

**Next to some of the form fields you will find little blue info icons ![("i")](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/src/public/images/info.gif). Hover the mouse over the info icon to see a small description of the meaning of that field next to it.**


![add experiment - meta data](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/add_experiment_meta_data.png)

This image shows the section for specifying information about the experiment like name, description and location, the investigator (you), contact options and an E-Mail template. On top you will also find an option to copy data from an old experiment (_"Daten kopieren von"_). This option can be ignored as it is not important. It can however be used to speed up the creation process a little for experiments which are similar to an old one, like for example a set of studies belonging to the same topic.
While the fields about the experiment, investigator and location should be self-explanatory, the E-Mail template labeled _"Bestätigungsemail"_ might need a bit of further explanation. In this textbox you can specify the E-Mail which will automatically be send out to new participants upon signup. On the left hand side below the field name "Bestätigungsemail" you will find a short list of placeholders like _"!liebe/r!"_, _"!vp_vorname!"_, _"!vp_nachname!"_, _"!termin!"_. Place the text cursor somewhere in your E-Mail template and click one of the placeholder names in order to have it inserted right at the cursor position. Before the confirmation E-Mail is send, all placeholders in your E-Mail will automatically be replaced by their corresponding, concrete value. For example _"!liebe/r!"_ will be replaced with a (gender specific) salutation, _"!vp_vorname!"_ and _"!vp_nachname!"_ will be replaced with the participants name and _"!termin!"_ will be replaced with the time and date the participant signed up for. This way you can click together an individualized E-Mail for your participants.


The following section shows the two different scheduling options of an experimant and explains how to use them properly. The two options are called _"Automatisch"_ and _"Manuell"_. You only have to specify **one** of both alternatives. If you choose _"Automatisch"_ you can leave the tab _"Manuell"_ untouched and vice versa. _"Automatisch"_ means that CORTEX will automatically compute open time slots, depending on experiment start and end dates, experiment duration and room working hours. _"Manuell"_ means that you have to specify every single time slot manually in a later step. While this is more monotonous work for you to do, it gives you more detailed control over the time slots.
_**Important:**_ Pay attention to which of both tabs you leave "active" before saving the new experiment, as the currently selected tab will influence which of both options are active for the experiment.
Both scheduling options allow you to specify the duration of an experiment session for one participant (_"Sitzungsdauer"_) in minutes and the decision whether you want your experiment to be publically displayed in the list of experiments or if it should be hidden and only be accesible through a special link you will provide to selected people only (_"In Liste anzeigen"_).


![add experiment - scheduling options (automatic)](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/add_experiment_scheduling_options_automatic.png)

This image shows the automatic scheduling options. You have to select a room in the field _"Labore"_. This is important, because without it you won't be able to save your experiment. In order to be able to select a room, you first have to add a new room in the corresponding section _"Labore"_ in the extended menu bar.
Furthermore you can specify the start and end dates of the experiment. This will influence the open time slot calculation. Only timeslots between these two dates will be offered to participants.
In the field _"Maximale Anzahl VP"_ you should specify the maximum total amount of people you would like to participate. After that amount of participants you specified here have signed up, no further time slots will be offered. "Max. Zahl gleichzeitiger Sitzungen" is the field where you specify how many participants should appear for your experiment at the same time. This value depends on how many participation spots you can offer in your rooms (limited for example by the amount of available desktop computers for digital experiments). The value influences how many free simultaneous time slots will be offered to participants. Once all simultaneous time slots have been taken, no further signups will be accepted for that timeslot. After you have saved your new experiment, the automatic timeslots will only be visible as options for new participants the the experiment signup process explained in 3.2). They will at first not appear in the tab _"Termine"_ in the administration details view of the experiment. Only after participants have signed up for an automatic time slot, the time slot will appear in the administration backend.


![add experiment - scheduling options (manual)](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/add_experiment_scheduling_options_manual.png)

This image shows the manual scheduling options. You are asked to specify this three settings:
* On which days time slots will be offered to participants (_"Tage"_)
* At which times (on the above days) time slots will be offered to participants (_"Sessions"_)
* How many participants can participate simultaneously at the same time (_"Max. Zahl an VPs pro Session"_).

Depending on the choices you make here, manual time slots will be inserted for the experiment. This "manual" time slots are independent of any room or working hours you might have configured. They give you more detailed control over the time slots you wish to offer. After you have saved your new experiment, the created manual timeslots will be visible in the tab _"Termine"_ in the administration details view of the experiment.
**Important:** Is is highly recommended to **not** change the scheduling option after timeslots are occupied. This would "mix" both scheduling options and CORTEX would probably not be able to handle this situation properly.

![add experiment - participant data](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/add_experiment_participant_data.png)

In the section labelled _"Angaben der Versuchspersonen"_ you will be able to specify which data fields new participants have to provide in order to sign up for your experiments. This refers to the signup form explained in 3.3). Some of the fields will offer a small dropdown option after you select them.

![add experiment - participant data field selection](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/add_experiment_participant_data_field_selection.png)

The dropdown contains only of two options: an empty line and a line with a star. Choose the empty line to offer the data field to the participant as optional. The participant may fill it out, but can also leave it blank. Choose the star to indicate that filling out the data field is mandatory. Your participant will not be able to complete his experiment signup before he fills this field.

Once you are done with specificating your new experiment, click the button _"Experiment hinzufügen"_ on the bottom of the page. The new experiment will then be saved. However, it will not be shown to site visitors until it is enabled, as explained in the following section.


4.1.2 Editing an existing experiment

![edit experiment - overview](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/edit_experiment_overview.png)

After successfully adding your new experiment, the view for editing experiment details (see image above) will display. You can return here anytime by hovering your mousecursor over "Administration" in the menu bar and then clicking on your experiment's name. In this view you can review or make modifications to the experiment settings you entered while adding your experiment by clicking the button _"Bearbeiten"_. The meaning of all options on this site has already been explained in the previous chapter. There are however two important buttons on top of this view: _"Aktivieren"_ and _"Löschen"_.
In order to publish your experiment on CORTEX so that participants can see, access and signup for it, you will have to click the _"Aktivieren"_ button. You can pause signup at any time later by clicking the _"Deaktivieren"_ button, which will appear instead once it has been activated.
By clicking the _"Löschen"_ button the experiment will vanish and completely disappear from the system. You might want to click this button after data acquisition has been finished. And even then it is not necessary to remove your experiment from **CORTEX**. You might aswell just leave it there for future review.


4.1.3 Managing an experiment's participants

![edit experiment - participants](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/edit_experiment_participants.png)

The above image shows a list of all signed up participants for a single experiment. You can reach it by clicking the tab labeled _"Versuchspersonen"_ from the view for editing experiment details (previous chapter).
The dropdown with the number in the upper left corner of the table controls how many entries are displayed per page. By clicking the column headings all table entries will be sorted according to their value in this column. In case you are looking for a specific entry you can enter the participants name, emailadress or choose the date of this appointment in one of the three empty boxes on the bottom of each column. Those are called "filter fields". On the bottom right of the table there is a navigaton bar consisting of a few buttons, allowing you to navigate through pages of the list.
In the first column, left to each participant's name, there is a small checbox. By checking one or multiple of these checkboxes and clicking one of the two buttons on the bottom of the page - _"Löschen"_ and _"E-Mail"_, you will either delete the selected participants data completely or send them an E-Mail. In the second case a small dialog box will open up, asking you to compose the E-Mail. Here you can aswell use placeholders, as already explained above.
If you click on a table row, the following dialog box presenting all data regarding the selected participant will display:

![edit participant details](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/edit_participant_details.png)

You can view, edit and delete the participant's the data here. In case someone requests to reschedule his appointment, you can select another timeslot in the dropdown box labeled _"Termin"_.


4.1.4 Managing an experiment's timetable

The following image shows an overview over all timeslots and signups for the current experiment. You can reach it by clicking on the thrid tab labelled _"Termine"_.
![edit experiment - time slots and signups](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/edit_experiment_timeslots_and_signups.png)

There are a few buttons for adapting the view of the timetable available. With the two small arrows in the upper left corner you can navigate forward and backwards in time. The three buttons in the upper right corner control whether you see a whole month, a whole week or just one day. Timeslots in this timetable view are not clickable. Depending on the scheduling option you've set for the experiment (automatic or manual), this timetable will show either only signups (automatic scheduling) or manually added timeslots (open or occupied, manual scheduling)
Below the timetable you will see a textual representation of all timeslots and signups. Only automatically allocated appointments will have a location in the column _"Ort"_. Signups for manually created timeslots don't have a locations assigned. Each row in this table represents a timeslot. You will see the date, time and a list of signed up participants for that timeslot.
By clicking the "E-Mail" button you can send an E-Mail message to all participants for that timeslot simultaneously. This is useful for example in case you need to cancel a timeslot and revoke the appointments. The button "Ändern" alows you to modify time and date of a timeslot. The button "Löschen" will completely remove the timeslot and all signups for it. Please be aware that CORTEX will not inform the participants of a timeslot when you delete it or change time or date. You need to take care of the communication yourself.
In case you selected the manual scheduling option for your experiment, another button will appear below the table labeled _"Termin hinzufügen"_. Clicking on it will reveal the following dialog box:

![add manual timeslot](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/add_manual_timeslot.png)

Use this dialog to add new open timeslots for manual scheduled experiments. You can use it anytime, even after the experiment has started and other timeslots are already taken.


## 4.2 Managing participants
In order to view, modify or remove participant data of an experiment, hover your mouse cursor over the menu entry _"Versuchspersonen"_. The menu will have entries for viewing only participants of specific experiments (filtered list). If you instead click on the menu entry _"Versuchspersonen"_ itself, a table showing all participants regardless of the experiment is shown (unfiltered):

![view participant list](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/view_participant_list.png)

This list has exactly the same functionality as the participant list which you can reach through the _"Administration"_ menu (tab _"Versuchspersonen"_). Please refer to the previous chapter for a detailed explanation of your possibilities here.


## 4.3 Managing rooms
CORTEX offers also a room management. This is relevant only for automatic scheduling mode. If you selected manual scheduling mode, the room data will have absolutely no effect on your experiment and you can disregard it in that case. Hover your mouse cursor over the menu entry _"Labore"_ to either view, delete or edit existing rooms or add a new one.

### 4.3.1 Adding or editing a room

![edit room details](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/edit_room_details.png)

This image shows the view for adding or editing a room to **CORTEX**. You can give your room a name, specify an address, room rumber and room capacity in form of amount of work spaces available (_"Anzahl der Arbeitsplätze"_). The amount of work spaces in this room as effect on the amount of timeslots the automatic scheduling mode will calculate. This means if you enter a number of for example "5" here, assign this room to an experiment in the _"Administration"_ menu, **CORTEX** will offer each timeslot in this room exactly 5 times, because it assumes that this room is capable of hosting 5 participants at the same time. The checkbox labeled _"Aktiviert"_ controls if this room is active or not. In case its not active, no timeslots will be offered for it to new participants. Changes to this form will be saved upon clicking the button on the bottom of the page.


### 4.3.2 Managing a room's working hours

There is another very important tab for rooms, labeled _"Öffnugnszeiten"_. Here you specify the "working hours" of a room, meaning the times when someone sits there and waits for participants. "Working hours" are specified in a timetable like view which looks like the following:

![edit room working hours](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/edit_room_working_hours.png)

The timetable here can be navigated as you already know it from the timeslot / signup timetables. The checkbox on the bottom controls whether signups should be displayed in small yellow boxes aswell (see image). The larger blue boxes are the room working hours. Only those can be added or modified by you. You can add "working hours" by clicking and dragging your mouse somewhere inside the timetable. The resulting blue boxes can be moved by "dran and drop". You can only specify working hours on a daily basis. Regular working hours or series of working hours aren ot supported so far. In case you wish to add working hours for the upcoming weeks you have to navigate to the next weeks by using the small arrow pointing to the right in the upper left corner of the timetable. Click the buttom _"Labor ändern"_ on the bottom left in order to save the working hours for that room.


### 4.3.3 Viewing all experiments assigned to a room

![view room experiment associations](https://raw.githubusercontent.com/Niehztog/cortex_uk/master/docs/wiki_images/view_room_experiment_associations.png)

This iage shows the last tab of the room editing pages labeled _"Experimente"_. Nothing can be changed here. This view merely shows a li st of all experiments who currently have this room assigned. By clicking on the experiment name you can navigate directly to the administration page of the experiment.

# 5 Conclusion
I hope this guide shed a little light on the ideas how **CORTEX** should be used. In some places the user interface might not be optimal. In case you have any improvement ideas, suggestions or questions regarding **CORTEX** or this guide, please do not hesitate to contact the me - the author.