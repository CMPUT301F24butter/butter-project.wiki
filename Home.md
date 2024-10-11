# **CRC Cards:**

# **User:**

## User:
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Contains user information | UserDB |
| Attributes include device ID, name, privilege(s), optional facility, etc. | UserListDB |
| Attributes can be updates, but all updates will have a corresponding call to the UserDB in order to keep data consistent |

## UserDB:
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Manages a Firebase collection of users | User |
| Each document is uniquely identified by a user’s device ID, and the fields within each collection are the attributes of the User class | UserListDB |
| Can add documents |
| Can remove documents |
| Can edit the fields of a document |
| Can return a User object |
| Can return a list of all users in the collection |

## UserListDB:
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Manages a Firebase collection of lists of users | User |
| These lists may be event waitlists, event draw lists, event registration lists, event cancellation lists | UserDB |
| Each list (document) is uniquely identified by an ID | Event |
| The fields of the collection are the unique device IDs of users in that list, as to represent the User being in that list |
| Can add to a list |
| Can remove from a list |
| Can create new lists | 
| Can return entire lists |

# **Event:**

## Event:
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Contains information about an event | EventDB |
| Attributes include id, name, organizer, facility, capacity, time, place, etc. | User |
| Organizer attribute is the unique device ID of the User who is organizing the event| UserDB |
| When an Event object is created, new UserListDB collections are created for all necessary User lists, and the unique ID of these lists are set as attributes of the Event object | UserListDB | QRCode |
| Event objects also contain a reference to the unique ID of its corresponding QR code | QRCodeDB
| Event objects also contain a reference to the unique ID of its corresponding PosterImage | PosterImage |
| Attributes can be updated, but all updates will have a corresponding call to EventDB in order to keep data consistent| PosterImageDB |

## EventDB:
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Manages a Firebase collection of events| Event |
| Each document is uniquely identified by Event ID, and the fields within the collection are the attributes of the Event class |
| Can add documents |
| Can remove documents |
| Can edit/update the fields of a document |
| Can return a list of all Events in the collection |





# **QRCode:**

## QRCode:
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Contains a QR Code for a given Event | Event |
| QR Code directs users to information about an event | User |
| QR Code allows users to enter the waitlist for events |

## QRCodeDB:
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Manages a Firebase collection of all QRCodes | QRCode |
| QR codes are uniquely identified by an ID | Event |

# **PosterImage:**

## PosterImage:
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Contains a poster image for a given Event | Event |
| Poster image provides visual information/context about an Event | User |

## PosterImageDB:
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Manages a Firebase collection of all PosterImages | PosterImage |
| PosterImages are uniquely identified by an ID | Event |
| Poster images can provide visual information / context about an event |





