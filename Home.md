# Meals Menu Alexa Skill Setup Instructions

The Meals Menu Alexa Skill provides read access to your personal Meals Menu Google Sheet. Follow the instructions below to get started with your own Meals Menu.

Prerequisites:
   * An Alexa compatible device
   * A free Google account
   * A desktop web browser (recommended over mobile)

Meals Menu setup instructions:
1. Enable the "Meals Menu" skill in the Alexa mobile app or on your Alexa device by saying "Alexa, start Meals Menu".  If Alexa asks if you would like to enable, tell her "yes". When the skill is enabled Alexa should respond with "Which meal and day would you like to know?". Just say "Alexa, exit" and complete the rest of the instructions below.
2. Create your personal "Meals Menu" Google sheet:
   * Login to your Google account, if you are not already logged in.
   * Navigate to the "Meals Menu Template" Google sheet: https://docs.google.com/spreadsheets/d/1CeN--2e88JeP_DrmEbDjBlMeG1lMayaU8ZPn52O9tCM
   * Click: File > Make a Copy, then type a name that you want to use for the sheet and click "OK"
   * After your copy of the sheet loads, click: Tools > Script Editor
   * Follow the steps at the top of GetMeals.gs code file.
3. After you have the API URL from the previous step, create a yellkey short URL:
   * Navigate to yellkey: https://www.yellkey.com
   * Paste the URL in the "full url" textbox then click "generate yellkey"
   * Make a note of the single pronounceable key word that will display below the button. This is your temporary key word that will be used to connect Alexa to your Google sheet. The key word will expire after 5 minutes.
4. Now that you have your temporary API URL key word we can connect your Meals Menu Google sheet to your Alexa account:
   * Tell Alexa: "Alexa, ask Meals Menu to setup"
   * Alexa will ask "What is your API URL key word?". Respond by clearly stating the key word that was generated from yellkey.
   * Alexa will respond asking for your passphrase. Speak the passphrase that you entered in the Google sheet code from step 1.
   * Alexa will respond "The API URL has been set"
5. Alexa should now be connected to your Meals Menu Google sheet. Do a simple test.
   * Navigate to the Meals Menu Google sheet and update the first "Week of" date in the sheet to be the starting date of the current week. The "Week of" date can be any day of the week but is normally a Sunday or Monday.
   * Try it out by asking Alexa: "Alexa, ask Meals Menu what is for breakfast tomorrow?"