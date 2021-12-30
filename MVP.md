
## iLoveYouBecause MVP

### About
iLoveYouBecause is a web app that allows users to periodically send their loved ones reasons why they're loved. These reasons are sent via text, and the receiver is able to unsubscribe at any time.

### Technical Requirements
#### Hosting
Netlify will be used to host the app.

#### Build Failure
Prevent commits from being deployed if build has failed
- If errors, build failed

#### User Authentication
Users are authenticated via email. However, 2FA via SMS is required to prevent excess unauthorized logins. The user must go through 2FA each time they want to log in.

##### Features
 - 2FA via Email
 - Forgot Password
 - Change Phone Number

#### Account Settings
The user is able to access account settings from activating the hamburger menu.

##### Features
 - Log out
 - Change password
	 - Email
 - Update phone number
 - Full CRUD on contacts
	 - Each contact has a default interval of 1 day
	 - Users can update this interval for each of their contacts
 - Partial CRUD on reasons
	 - Cannot update sent reasons
 - Reasons
	 - Sent reasons are archived
	 - LRU cache on archived reasons (200, or so)
	 - 180 character limit



##### Monetization

