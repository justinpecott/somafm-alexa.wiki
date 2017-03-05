## Amazon Developer Account
Go to [Amazon Developer Portal](https://developer.amazon.com) and create an account if you haven't already.

## Steps to Create the Skill
1. Navigate to the Alexa tab and then click on _Get Started >_ in the Alexa Skills Kit section.
2. Enter the following values on the Skill Information page
    - Skill Type: Custom Interaction Model
    - Language: English
    - Name: Soma FM
    - Invocation Name: soma fm
    - Audio Player: Yes
    - Click Next

    ![skill-id](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-skill-information.jpg)

3. Enter the following values on the Interaction Model page
    - Intent Schema (first text box): Paste the contents from [IntentSchema.json](https://raw.githubusercontent.com/justinpecott/somafm-alexa/master/speechAssets/IntentSchema.json)
    - Custom Slot Types:
        - Click Add
        - Enter Type: SOMA_FM_CHANNELS
        - Enter Values: Paste the contents from [SOMA_FM_CHANNELS](https://raw.githubusercontent.com/justinpecott/somafm-alexa/master/speechAssets/SOMA_FM_CHANNELS)
        - Click Save
    - Sample Utterances: Paste the contents from [Utterances.txt](https://raw.githubusercontent.com/justinpecott/somafm-alexa/master/speechAssets/Utterances.txt)
    - Click Save

    ![skill-id](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-interaction-model.jpg)

4. Copy the skill id and save it for use in the code.
    - The skill id is at the top of the page 
    
    ![skill-id](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-skill-id.jpg)

We need to move on to deploying the skill in Lambda before we can complete the rest of the skill setup. [Proceed to Step 2](https://github.com/justinpecott/somafm-alexa/wiki/Step-2.-Creating-and-Deploying-the-Lambda-Function)