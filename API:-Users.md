The User API is used to create and get users. Refer to the UserOptions API for altering the logged-in user's options.

**URL**: /api/user.php

# Create User

**Method**: `POST`

**Auth Required**: NO

## Directives

* `name` (**string**, required) - The user's name. Required.
* `password` (**password**, required) - The user's password. Required.
* `email` (**string**) - The email of the user. Possibly required; use the ServerStatus API to find out.
* `birthDate` (**timestamp**) - The date-of-birth of the user as a unix timestamp. Possibly required; use the ServerStatus API to find out.

## Response Tree
* sendUser
  * userName - The userName the user was created with.
  * insertId - The userId the user was created with.

## Exceptions
* `notSupported` - If trying to create a user when the vanilla login subsystem is not enabled.
* `loggedIn` - If a session token was provided.
* `emailInvalid` - If the specified email is invalid.
* `ageMinimum` - If the specified birthdate is too young. Exception information tree includes:
  * `ageMinimum` - The current minimum age on the system.
  * `ageDetected` - The age that was interpreted based on the submitted timestamp.
* `nameTaken` - If the specified userName is already in use.
* `userCreationFailed` -  If the user creation failed for unknown reasons.

# Get User(s)

**Method**: `GET`

**Auth Required**: YES

## Directives

* `id` (**int**) - The user's ID. `userIds` can be used instead to get results for multiple users at once, however returned results may be cached, whereas using `id` will generally get fresh results.
* `userIds` (**list\<int\>**) - A list of user IDs to filter by. Note that the results for this directive may be cached; for fresh results, use the `id` parameter to query a single user instead.
* `userNames` (**list\<string\>**) - A list of user names to filter by.
* `sort` (**enum<"id", "name">**) - How to sort the users, either by id or name. Default is id.
* `info` (**list<enum<"profile", "groups", "self">>**) - What information to include in the response. Valid options are:
  * `profile` (default) - User profile information: avatar, nameFormat, messageFormatting, joinDate
  * `groups` (default) - User group information: mainGroupId and socialGroupIds
  * `self` (default) - User's own information: defaultRoomId, options, parentalAge, parentalFlags, ignoredUsers, friendedUsers, favRooms, and watchRooms. Only available if the user is the logged-in user, or the authenticated user is an administrator.
* `showOnly` (**enum<"banned", "!banned", "friends", "ignored">**) - A specific filter to apply to users. Options are:
  * `banned` - Only include banned users. Only allowed if the user is allowed to administer users.
  * `!banned` - Only include unbanned users. Only allowed if the user is allowed to administer users.
  * `friends` - Only include users the user is friends with.
  * `ignored` - Only include users the user is ignoring.

## Response Tree
* users (**array\<user\>**)
  * avatar
  * profile
  * nameFormat
  * messageFormatting
  * joinDate
  * mainGroupId
  * socialGroupIds
  * defaultRoomId
  * options
  * parentalAge
  * parentalFlags
  * ignoredUsers
  * friendedUsers
  * favRooms
  * watchRooms