## Minutes - 27/11/2024

**Time**: 1430-1500.

**Attendees**: Kirsty Balfour, Sofiat Olaosebikan.

### Progress Made

- Hosted my express.js server on vercel, can be found [[here](https://evergreen-budgeting-server.vercel.app/)](https://evergreen-budgeting-server.vercel.app/).
- Dealt with CORS errors when trying to post data from the registration form to my backend.
    - May have introduced security vulnerabilities, have yet to look into this.
- Hosted my database on Supabase.
- Successfully connected the frontend, backend and database both locally and when deployed.
    - Means the entire web app should work remotely and no longer just locally.
- Added unique check on email and username fields in the registration form to ensure they don’t already exist in the database.
- Changed form styling to use material angular
- Added success and register messages when the user registers
- Hashed user passwords with a salt
- Redirects to the login page when successfully registered
- Only allows the user to access the login and registration pages if not already logged in
- Added popups to explain why a page isn’t accessible
- Can now login with accounts created
- Welcome message on home page with the users username
- Logout button
- Added password strength check on registration form
- Implemented continuous deployment GitHub Action
- Created the category entity both locally and on the hosted database

**Logged Time**

| Day | Date | Hours Spent | Total Hours | Progress Made |
| --- | --- | --- | --- | --- |
| Wednesday Afternoon | 20/11/2024 | 1445-1730; 1800-2200 | 6.75 | Hosted express.js server on vercel and managed to make a successful http call from the front end but got an error with the server. Fixed error when making a call to the server and successfully linked up the frontend, backend and database both locally and deployed |
| Thursday |  |  |  |  |
| Friday |  |  |  |  |
| Saturday |  |  |  |  |
| Sunday |  |  |  |  |
| Monday |  |  |  |  |
| Tuesday | 26/11/2024 | 1030-1700; 2000-2200; 2300-0000 | 9.5 | Added unique check on email and username fields in the registration form to ensure they don’t already exist in the database; changed form styling to use material angular; added success and register messages when the user registers; redirects to the login page when successfully registered; only allows the user to access the login and registration pages if not already logged in; added popups to explain why a page isn’t accessible; can now login with accounts created; welcome message on home page with the users username; logout button; hashed database passwords; implemented password strength validator; implemented continuous deployment to firebase and vercel; created the category entity both locally and on the hosted database |
| Wednesday Morning |  |  |  |  |

### Questions

- Do I need to worry about cookie notices do you know?
- How about privacy notices or terms and conditions?
    - *Don’t worry too much about this but acknowledge these considerations in the diss*
    - *Not a full-scale public application but do mention the things that would need to be done if it was made into such*
    - *Put a disclaimer on the page about the privacy and security risks for the user to use it*

### Objectives for the Next Week

- Finish the transactions form
- Set up budget page