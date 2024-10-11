# **CRC Cards:**

# **User:**

## User:
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Contains and manages user information | UserDB |
| Attributes include device ID, name, privilege(s), optional facility, etc. | UserListDB |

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

# **QRCode:**

## QRCode:
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Contains a QR Code for a given Event | Event |
| QR Code contains information about an event | User |

# **PosterImage:**

## PosterImage:
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Contains a poster image for a given Event | Event |
| Poster image provides visual information/context about an Event | User |





