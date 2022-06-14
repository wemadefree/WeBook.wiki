# UserHasNoPersonException

UserHasNoPersonException is made specifically for when you have logic that is person dependent, but you have been supplied a user that does not have a person associated with it. In most cases a user will have, or should have, a person associated, but it is possible for this not to be the case, so you must check this, and if the user has no person and you require it, you should throw this exception.

A practical example would be if you are getting events that a user is associated with. Events are connected to people and rooms (as resources). Thus if you want to get the events for a user you need to get it through its associated person. If there then is no person connected to the given user, then it would make sense to raise this exception.