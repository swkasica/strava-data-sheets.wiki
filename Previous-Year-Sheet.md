This walkthrough will cover setting up a sheet that will automatically maintain a copy of your last 12-months of Strava activities. You must successfully complete the [Setup walkthrough](https://github.com/swkasica/strava-data/wiki/Initial-Setup) prior to this walkthrough.

## Step 1: Run the function
Everything needed for this step is encapsulated in one function `createPreviousYearSheet`. From the text editor in your script project, run this function.

![click-create-function](https://i.imgur.com/CLy0ytH.png)

Depending upon how many activities you post to Strava in a year, this process could take awhile.

## Step 2: Kickback and relax
Inside your spreadsheet, you will see a new tab has been created and its rows are being populated with Strava activities.

## Step 3: Verify trigger
This sheet will auto-update, adding new activities and pruning old activities automatically because `createPreviousYearSheet` created a [Google Apps Script Trigger](https://developers.google.com/apps-script/guides/triggers), which is sort of like a cronjob on this platform. View your project's triggers by clicking on the stopwatch-looking button on the main menu of the script editor.

![trigger-button](https://i.imgur.com/Gzq68XO.png)

Verify that this has been established by navigating to the script project's triggers. You should see a row in a table exactly like below.

![trigger-table](https://i.imgur.com/Fpw61QC.png)

***

The previous-year sheet is now complete!
