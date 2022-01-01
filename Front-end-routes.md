<!--- + Nav bar at the bottom
    + button that links to home page
    + settings button that links to settings page 
--->

+ gear in the top left if ur on the dashboard link to settings
+ on all other pages this space is used for a back button
+ cookie agreement at the bottom, sticky

/ (splash)
+ info page with a link to sign up
+ login form
+ link to forgot password page

/ (if theyre logged in) 
+ dashboard
+ a list of contacts sorted by last to receive a msg
+ search bar at the top to filter contacts
+ list of contact index item, clickable
+ clicking a contact, sends the user to the contact show (details) page
+ link to create contact form
+ add a contact message if no contacts

/contacts/:contactId
+ contact show page
+ a button to create reason(s) (larger if there are no reasons)
+ link to edit contact form
+ two tabs
+ first tab by default is unsent reasons
+ second tab is the archive of sent reasons
+ indicator of when the reason will be sent under the first reason
+ reasons are sorted by created at by default, reasons can be rearranged, updating when they will be sent, top to bottom soonest to later, swaps the innerText, and their bodies in the backend
+ drag icon on left
+ button to delete reason, trash can all the way on the right
+ button to edit reason, on the right, to the left of the delete
+ clicking edit opens a modal with the 1 input field, body, click out to cancel, click x on the top right, click update to submit form

/contacts/new
+ create contact heading
+ create contact form
+ submit button with fields

/contacts/edit/:contactId
+ edit contact heading
+ edit contact form (same as create form)
+ delete contact button, opens an are u sure modal

/reasons/new
+ create reasons heading
+ 1 field form with a plus button underneather (add another reason)
+ submit button

/settings/forgotPassword
+ form to send the password reset

/settings/:userId
+ form to update user info

/resetPassword
+ form to reset password