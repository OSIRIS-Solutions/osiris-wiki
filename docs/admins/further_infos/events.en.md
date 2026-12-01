---
tags:
- events
---

# Manage events

You can also use OSIRIS to manage and plan events such as conferences, meetings or other events. You can activate or deactivate the function under **Settings &#8594 Functions &#8594 Calendar and events**.

![Events function](screenshots/events_funktion.png)
///caption
You can deactivate the **Events** function here if you do not want to use it
///

Under the **Activities** sub-item, you can assign the **Create and manage events** right to the roles so that certain people can create events in OSIRIS.

Further explanations on events can be found [here](/users/events/).

## Permission for event invitations

<!-- md:version 3.0.0 -->

From OSIRIS **3.0.0** (beta), authorised people can send invitations through the OSIRIS inbox. In [role and permission management](../user_roles/roles_rights.md), assign **Invite people to events** (`conferences.invite`) to the relevant roles under **Activities, Journals and Events**.

The events feature must be enabled. The invitation permission is independent of `conferences.edit` and `conferences.delete`: permission to create or edit events does not grant permission to send invitations. Event creators also need the invitation permission. Authorised people can invite others to existing events without being able to edit those events.

Recipients must be active people with a username; self-invitations are excluded. Each submission can include up to 100 recipients and an optional shared message of up to 2000 characters. An invitation creates an inbox message with a link to the event. It changes neither the participant list nor the list of interested people. No additional mail configuration is required.

The [event guide](../../users/events.md#invite-people-to-an-event) explains the steps for senders and recipients.
