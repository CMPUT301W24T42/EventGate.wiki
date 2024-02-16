# MainMenu
### MainActivity
| Responsibilities | Collaborators |
| --- | --- |
| Displays a button that sends user to AttendeeActivity  | AttendeeActivity |
| Displays a button that sends user to OrganizerActivity | OrganizerActivity |
| Displays a button that sends user to AdministratorActivity | AdministratorActivity |

# Attendee
### AttendeeActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allows an attendee to edit their personal information | AttendeeEditFragment |
| Allows an attendee to edit their profile picture | ProfilePictureFragment |
| Displays the events of an attendee | Attendee |
| Displays a button that allows an attendee to scan QR code | AttendeeQRScan |
| Allows user to go back to the main menu | MainActivity |

### AttendeeEditFragment
| Responsibilities | Collaborators |
| --- | --- |
| Allows an attendee to edit values displayed | AttendeeController |
| Allows an attendee to enable/disable geolocation tracking |  |
| Sets a default profile picture once the user's name is entered | AttendeeController |
| Validates changes made to attendee information |  |

### ProfilePictureFragment
| Responsibilities | Collaborators |
| --- | --- |
| Allows an attendee to upload a profile picture | AttendeeController |
| Allows an attendee to remove a profile picture | AttendeeController |

### AttendeeEventActivity
| Responsibilities | Collaborators |
| --- | --- |
| Displays information regarding an event | Event |
| Displays announcements regarding an event | Event |
| Allows attendee to swipe through posters for an event | Event |

### AttendeeController
| Responsibilities | Collaborators |
| --- | --- |
| Adds an event to the list of events and updates AttendeeActivity | AttendeeActivity |

### AttendeeDB
| Responsibilities | Collaborators |
| --- | --- |
| Create a new attendee with a name, homepage, and contact information in the Firebase Firestore database | AttendeeDBConnector
| Update the values of an attendee in the Firebase Firestore database | Attendee |
| Read the values of an attendee from the Firebase Firestore database |  |
| Delete an attendee from the the Firebase Firestore database |  |

### AttendeeDBConnector 
| Responsibilities | Collaborators |
| --- | --- |
| Connects to the Firebase Firestore database | AttendeeDB |

### Attendee
| Responsibilities | Collaborators |
| --- | --- |
| Keeps list of an attendee's events |  |
| Keeps the personal information of an attendee |  |

# Organizer
### OrganizerActivity
| Responsibilities | Collaborators |
| --- | --- |
| Displays the events of an organizer | Event |
| Displays a button that allows organizer to create a new event | EventController |
| Allows Organizer to see on a map where users are checking in from |  |
| Displays a button that sends Organizer back to the main menu | MainActivity |

### CreateEventFragment
| Responsibilities | Collaborators |
| --- | --- |
| Allows an organizer to name the event | EventController |
| Allows an organizer to generate a new unique QR code that allows an attendee to check-in | QRCodeController |
| Allows an organizer to generate a promotional QR code that links to an event's information and poster | Event |
| Allows an organizer to reuse an existing QRCode for check-ins | QRCode |

### EventEditFragment
| Responsibilities | Collaborators |
| --- | --- |
| Allows an organizer to view the list of attendees that have checked in to the event | Event |
| Allows an organizer to create and send notification/alerts to attendees | AlertEditFragment |
| Allows an organizer to upload an event poster | EventController |
| Allows an organizer to track real-time attendance and receive alerts for milestones | Event |
| Allows an organizer to share the QR code image to other apps |  |
| Allows an organizer to view map that shows where attendees are checking in from |  |
| Allows an organizer to see how many times an attendee has checked in | Event |
| Allows an organizer to enable/disable geolocation tracking |  |

### AlertEditFragment
| Responsibilities | Collaborators |
| --- | --- |
| Gets input to from user to create an alert for an event | EventController |

# Administrator
### AdminActivity
| Responsibilities | Collaborators |
| --- | --- |
| Verifies that user is an admin |  |
| Displays all events created | Event |
| Allows an administrator to see the information of any event | Event |
| Displays all users on the app |  |
| Allows an administrator to see the profile of any user | Attendee |
| Allows user to go back to the main menu | MainActivity |

# Event 
### EventController
| Responsibilities | Collaborators |
| --- | --- |
| Updates the event list by adding or removing| Event |

### EventDB
| Responsibilities | Collaborators |
| --- | --- |
| Creates a new event in the Firebase Firestore database | EventDBConnector |
| Updates the information/values of an event in the Firebase Firestore database | Event | 
| Read the information/values of an event in the Firebase Firestore database |  |

### EventDBConnector
| Responsibilities | Collaborators |
| --- | --- |
| Connects to the Firebase Firestore database | EventDB |

### Event
| Responsibilities | Collaborators |
| --- | --- |
| Keeps a list of the events| CreateEventActivity |
| Keeps a list of alerts linked with its corresponding events| AlertEditFragment |
| Keeps a list of posters with its corresponding events|  |

# QRCode
### QRCodeScanner
| Responsibilities | Collaborators |
| --- | --- |
| Allows user to scan a QRCode|  |

### QRCodeController 
| Responsibilities | Collaborators |
| --- | --- |
| Updates the QRcode list by adding or removing| QRCode |

### QRCode
| Responsibilities | Collaborators |
| --- | --- |
| Keeps a list of all the QRCodes generated|  |