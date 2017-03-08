## AWS Account
Go to [AWS Management Console](https://aws.amazon.com) and create an account.

## Update the Skill ID in the Code
1. Clone the code to your local machine.
2. Open [js/Constants.js](https://github.com/justinpecott/somafm-alexa/blob/master/js/constants.js)
3. Update the value of the appId variable (line 6) to the skill id you saved from step one and save the file.

## Package the Code
Assuming your local machine is set up for [Node](https://nodejs.org/en/) and [NPM](https://www.npmjs.com); here are the steps.

    cd js
    npm install
    zip -r ../soma.zip .

We'll come back for that soma.zip later.

## Create an AWS Role for access to Lambda, CloudWatch Logs and DynamoDB.
1. Log in to the [AWS Management Console](https://console.aws.amazon.com/console/home?region=us-east-1)
2. Make sure you're in US-East by checking the top right corner as Alexa skills need to be in this region.
    - If you're not select it from the drop down in the upper right corner
    
    ![us-east](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-us-east.jpg)

3. Select IAM from the services list or drop down.

    ![iam](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-iam.jpg)

4. Select Roles from the left sidebar

    ![roles](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-roles.jpg)

5. Click Create New Role
    - Name: alexa-soma-fm
    - Click Next Step
    - In AWS Service Roles Select AWS Lambda

        ![role-type](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-role-type.jpg)

    - In Attach Policy Select the following
        - AmazonDynamoDBFullAccess
        - CloudWatchLogsFullAccess

        ![attach-policy](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-attach-policy.jpg)

    - Click Next Step
    - Click Create Role

## Create the Lambda Function
1. Log in to the [AWS Management Console](https://console.aws.amazon.com/console/home?region=us-east-1)
2. Make sure you're in US-East by checking the top right corner as Alexa skills need to be in this region.
    - If you're not select it from the drop down in the upper right corner

    ![us-east](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-us-east.jpg)

2. Select Lambda from the list of selections

    ![lambda](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-lambda.jpg)

3. Click Create Lambda Function

    ![create-lambda](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-create-function.jpg)

4. Select Blueprint Page
    - Select Blank Function

    ![blueprint](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-blueprint.jpg)

5. Configure Triggers Page
    - Click in the box with the dotted line and select Alexa Skills Kit
    - Click Next

    ![configure-triggers](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-configure-triggers.jpg)

6. Configure Function Page
    - Name: SomaFM
    - Description: Anything works
    - Runtime: Node.js 4.3
    - Code Entry Type: Upload a Zip
    - Function Package: Select the _soma.zip_ from your machine
    - Encryption Handlers: Skip this section
    - Handler: index.handler
    - Role: Choose an existing role
    - Existing Role: alexa-soma-fm
    - Leave everything else at defaults
    - Click Next

    ![configure-function](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-configure-function.jpg)

7. Review Page
    - Click Create Function
8. Lambda Page
    - Copy the Amazon resource name and save it for use in the skill
    - The Amazon resource name is at the top right of this page and starts with 'arn'

    ![arn](https://github.com/justinpecott/somafm-alexa/blob/master/img/wiki-arn.jpg)

We can now finalize the skill in the developer portal. Proceed to [Step 3](https://github.com/justinpecott/somafm-alexa/wiki/Step-3.-Finish-the-Skill-in-the-Developer-Portal).