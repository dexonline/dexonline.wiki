There is a special `User` record with `id = 0` for anonymous users.

Column | Description
------ | -----------
`id` | Unique numeric ID
`nick` | User's nickname.
`email` | User's email address.
`name` | User's full name (optional).
`detailsVisible` | True if the user opted to show their email and full name publicly.
`password` | User's password. Can be empty for previous OpenID accounts that were never claimed after the conversion to regular accounts.
`moderator` | Bit mask of the user's privileges.
`widgetMask` | Bit mask of the user's choice of widgets for the home page. Defaults to all widgets if null.
`widgetCount` | Number of available widgets at the time when the `widgetMask` was saved.
`medalMask` | Bit mask of the user's earned medals.
`noAdsUntil` | For donors who had banners hidden, time limit when banners should reappear.
`anonymousDonor` | True if the user chose to donate anonymously and not have medals displayed on their user profile page.
`hasAvatar` | True if the user has uploaded an avatar image. The image itself is stored on the static server.
