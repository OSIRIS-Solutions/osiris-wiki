---
tags:
- events
---

# Events in OSIRIS

OSIRIS can be used for the centralised management of upcoming conferences, congresses or other events. Events are a function that must be activated by the administration. If you cannot find a tab for events in the menu on the left and/or do not have the rights to add new events, please contact your administration.

## Create new event

To create a new event, you can either use the drop-down menu at the top left for **Add activity** or select the events page on the left in the menu and click on **:heavy_plus_sign: Add event**.

A form will open in which you must enter the following information:

- Short title of the event
- Type: You can choose between Local, National or International. The selection can be customised via [Vocabulary](/admins/content/vocabulary/)
- Date of the event
- Location of the event

![Event.form](screenshots_events/add_event.png)
///caption
Form to add an event in OSIRIS
///

You can also enter further details here, such as a longer title or a URL for the event.

If [Research areas](/users/topics/) or [Keywords](/users/content/keywords/) are activated in your instance, you can link your event to existing ones in the lower section of the form.

![Link events](screenshots_events/link_events.png)
///caption
If activated, you can also link your event to research areas or keywords
///

![Created event](screenshots_events/created_event.png)
///caption
Your created event looks like this
///

You can edit or delete the event from its detail page. The event description appears above the other details. From OSIRIS **3.0.0** (beta), longer descriptions initially appear as a preview. Use **Show more** to expand the full text and **Show less** to collapse it again. Images fit within the available width and screen height.

## Participation in events

All OSIRIS users are shown the events entered on the right-hand side of the start page. By clicking on the **Interested** and **Participant** buttons, users can record their participation or interest in the event.

![Display Events](screenshots_events/anzeige_events.png)
///caption
This is how the events entered in OSIRIS are displayed on the start page of each user
///

The number on the buttons shows you how many users have already registered their participation or interest. If you go to the event entry, you will also see the names of the people.

![Display participants](screenshots_events/events_participants.png)
///caption
On the event page, you can see which people from your organisation are still interested in or even attending the event
///


## Invite people to an event

<!-- md:version 3.0.0 -->

From OSIRIS **3.0.0** (beta), you can draw other people's attention to an event. You need the **Invite people to events** permission (`conferences.invite`). If **Invite people** is not shown, contact your administrator.

1. Open the event detail page and click **Invite people**.
2. Search for the recipients in the selection field. You can select multiple people and remove individual selections. Active people with an OSIRIS username are available, except yourself. You can invite up to **100 people** per submission.
3. Optionally add a **Personal message** of up to **2000 characters**. The same message is sent to all selected recipients and appears as a quote in the invitation.
4. Click **Send invitations**. Use **Cancel** or close the dialog to return to the event without sending anything.

The selected people receive a message in their OSIRIS inbox with your name, the event title and your optional personal message.

### Receive an invitation

Open the invitation in your inbox and click **View event**. On the event page, you can choose to participate or show interest and withdraw either choice later.

**An invitation does not automatically add you as a participant or an interested person.** You can mark the message as read or delete it like other inbox messages. Deleting the message does not decline the invitation or change any participation or interest you have already recorded.

## Link an event to an activity

At the bottom of the event page, you have the option of linking the event to activities.

![Link activity](screenshots_events/events_activity.png)
///caption
Here you can add an activity to the event
///

By clicking on **:heavy_plus_sign: Add contribution** you will be forwarded directly to the [Add activity](/users/content/create_content/) page. The activity type *lecture* is preselected here and already filled in appropriately for the event.



If the administrators have configured the forms accordingly, you can also select the event to which the activity should be linked when creating an activity. In this case, the link is created automatically and you no longer need to add it manually.

![Event selection directly during creation](screenshots_events/aktivität_hinzufügen.png)
///caption
With the event selection, you can create the link between the event and the activity when you create the activity. You can search through all events entered in OSIRIS and select the appropriate one. You can also create a new event using the button at the top right if the appropriate event is not yet entered in OSIRIS. It will then be automatically selected and linked to the activity.
///

When linking to the event, some of the activity data is also automatically pre-filled. For example, the name of the event and the location are filled in, and the date of the activity is automatically set to the date of the event. This saves you a lot of time and means you no longer have to enter this data manually. Of course, you can still adjust the pre-filled data if, for example, the lecture does not take place on the same day as the event.

![Pre-filled data](screenshots_events/event_ausgewählt.png)
///caption
When you select an event while creating an activity, the time period, name of the event, location, and country are automatically pre-filled. The relevant fields are highlighted in green for a few seconds and a message appears indicating that the data has been transferred from the event.
//
