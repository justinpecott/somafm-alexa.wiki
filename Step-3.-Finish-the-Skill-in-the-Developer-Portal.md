## Steps Finish the Skill
1. Go back to the [Amazon Developer Portal](https://developer.amazon.com/) 
2. Navigate to the Alexa tab and then click on _Get Started >_ in the Alexa Skills Kit section.
3. Click Edit on the skill we were building before.
4. Select the configuration page from left sidebar.

    ![config-tab](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-configuration-tab.jpg)

5. Enter the following values on the Configuration Page
    - Service Endpoint Type: Custom Interaction Model
    - Geographical Region: North America
    - North America Box: Paste in the amazon resource name from the function in Step 2 
    - Account Linking: No

    ![skill-config](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-configuration.jpg)

6. Enter the following values on the Test Page
    - Run a few tests using the simulator for a sanity check and then click next.

    ![skill-id](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-testing.jpg)

7. Enter the following values on the Publishing Page
Most of these are up to you. Here are the values that popped into my head.
    - Category: Music and Audio
    - Sub Category: Streaming Services
    - Testing Instructions: Device must support audio player directives.
    - Where would you like this to be available: Everywhere Amazon distributes skills
    - Short Description: Listener-supported, commercial-free, underground/alternative internet-only radio.
    - Full Description: Over 30 unique channels of listener-supported, commercial-free, underground/alternative radio broadcasting to the world. All music hand-picked by SomaFM's award-winning DJs and music directors. For a full list of channels please visit somafm.com.
    - Example Phrases
        - Alexa Open Soma FM
        - Alexa Ask Soma FM To Play Indie Pop Rocks
        - Alexa Ask Soma FM What Song This Is
    - Keywords: somafm,music,alternative,indie,edm,underground,radio
    - Small Image: ![soma-108x108.jpg](https://github.com/justinpecott/somafm-alexa/blob/master/img/soma-108x108.jpg)
    - Large Image: ![soma-512x512.jpg](https://github.com/justinpecott/somafm-alexa/blob/master/img/soma-512x512.jpg)
    - Click Next

    ![skill-publish](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-publish.jpg)

8. Enter the following values on the Privacy and Compliance Page
    - No for all the yes/no questions and then your judgement on the rest.

    ![skill-id](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-privacy.jpg)

## Certification
Note that _**only**_ Soma FM can certify with the 'soma fm' utterance.