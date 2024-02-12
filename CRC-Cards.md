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
| Allows an attendee to add/remove profile pictures | AttendeeController |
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
### OrganizerActivity
| Responsibilities | Collaborators |
| --- | --- |
| Displays the events of an organizer | Organizer |
| Displays a button that allows organizer to create a new event | OrganizerController |

### OrganizerEditActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allows an organizer to generate a new unique QR code that allows an attendee to check-in | QRCodeController |
| Allows an organizer to generate a promotional QR code that links to an event's information and poster | QRCodeController |
| Allows an organizer to reuse an existing QRCode for check-ins | QRCode |
| Allows an organizer to view the list of attendees that have checked in to the event | Event |
| Allows an organizer to create and send notification/alerts to attendees | AlertEditActivity |
| Allows an organizer to upload an event poster | EventController |
| Allows an organizer to track real-time attendance and receive alerts for milestones | Event |
| Allows an organizer to share the QR code image to other apps | Event |
| Allows an organizer to view map that shows where attendees are checking in from |  |
| Allows an organizer to see how many times an attendee has checked in |  |