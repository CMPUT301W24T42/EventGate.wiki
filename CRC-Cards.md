# Home
### Homepage
| Responsibilities | Collaborators |
| --- | --- |
| Displays a button that sends user to AttendeeMain  | AttendeeMain |
| Displays a button that sends user to OrganizerMain | OrganizerMain |
| Displays a button that sends user to AdministratorMain | AdministratorMain |

# Attendee
### AttendeeActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allows an attendee to edit their personal information | AttendeeEditActivity |
| Displays the events of an attendee | Attendee |
| Displays a button that allows an attendee to scan QR code | AttendeeQRScan |

### AttendeeEditActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allows an attendee to edit values displayed | AttendeeController |
| Validates edits made by attendee |  |
| Sends edits to AttendeeController |  |

### AttendeeEventActivity
| Responsibilities | Collaborators |
| --- | --- |
| Displays info and announcements regarding an event | EventController |

### AttendeeController
| Responsibilities | Collaborators |
| --- | --- |
| Adds an event to the list of events and updates AttendeeActivity | AttendeeActivity |


### Attendee
| Responsibilities | Collaborators |
| --- | --- |
| Keeps list of an attendee's events |  |
| Keeps the personal information of an attendee |  |


# Organizer
### OrganizerMain
| Responsibilities | Collaborators |
| --- | --- |
