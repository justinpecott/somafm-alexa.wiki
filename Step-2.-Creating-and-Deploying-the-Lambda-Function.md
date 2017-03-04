## AWS Account
Go to [AWS Management Console](https://aws.amazon.com) and create an account.

## Update the Skill ID in the Code
1. Clone the code to your local machine.
2. Open [js/Constants.js](https://github.com/justinpecott/somafm-alexa/blob/master/js/constants.js)
3. Update the value of the appId variable (line 6) to the skill id you saved from step one and save the file.

## Package the Code
Assuming your local machine is set up for [Node](https://nodejs.org/en/) and [NPM](https://www.npmjs.com); here are the steps.

    cd js
    npm build
    zip -r ../soma.zip .

We'll come back for that soma.zip later.