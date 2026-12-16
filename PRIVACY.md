# Lab Watch — Privacy

Lab Watch is a private tool for doctors at one hospital. It reads the doctor's own AyusLab lab-report account and keeps the results on the phone.

**What stays on the phone**
- Patient lists, lab results, admission sheets and scan reports are stored only on the phone, encrypted (AES-256) with a key held in the Android Keystore.
- The AyusLab login is stored in Android encrypted storage and is never sent anywhere except AyusLab.

**Google sign-in and Google Drive backup**
- If you sign in with Google, Lab Watch asks for one permission: access to its own hidden app folder in your Google Drive (`drive.appdata`) and your email address (to show which account is used).
- Lab Watch cannot see, open or change any other file in your Drive.
- Each night Lab Watch saves one encrypted backup into that hidden folder and keeps the last 7. The backup key is kept in the same hidden folder, so the backup can only be opened by Lab Watch signed in to the same Google account.
- No data is sent to the developer or to any other server. There are no ads and no analytics.

**Removing data**
- Settings → "Turn off Google backup" stops new backups.
- To delete the backups, open drive.google.com → Settings → Manage apps → Lab Watch → "Delete hidden app data", or remove Lab Watch's access at myaccount.google.com/permissions.
- Uninstalling Lab Watch removes all data from the phone.

Contact: kedarnaikwork@gmail.com
