You can replicate this system using your own Strava data without getting into the gritty parts of the Google Apps Script (GAS) code.

## Step 1: Create the infrastructure
This system uses [Google Sheets](https://www.google.ca/sheets/about/), free online spreadsheets provided by Google, to store a copy of the user's Strava activity data. The GAS [script project](https://developers.google.com/apps-script/guides/projects) automatically populates this Google Sheet when new activities are added to Strava.

### Step 1.1: Create a Google Sheet
The first step is to [create a new Google Sheet](https://docs.google.com/spreadsheets/u/0/) that will be dedicated to this system. Create a new, blank spreadsheet, and do not choose any template.

![create-blank-google-sheet-project](https://i.imgur.com/c71PBha.png)

The name of the spreadsheet does not matter; title it anything you want, but note the Google Sheet ID located in the URL. This sequence of letters and numbers is unique to every Google Sheet and is located between the `d/` and the `/edit`. 

![sheet-id](https://i.imgur.com/YmWMFeX.png)

For example, this sheet id is: `1Nx2arM59N5kNRU4i8P6Kohip4DEhO4unyoAS0lHoJBE`. Copy-and-paste this ID in a text document. You will need it again in Step 3.2. 

### Step 1.2: Create a script project
Within your newly created Google Sheet, open the script editor in the toolbar, which under "Tools" > "Script editor."

![script-editor-menu](https://i.imgur.com/b9XC5jf.png)

As with the spreadsheet, the name is not consequential, but for sanity's sake, give it the same name as the spreadsheet. 

![script-editor-menu](https://i.imgur.com/zrp6TAs.png)

You have now created a spreadsheet to house Strava activity data and a script project to run everything.

## Step 2: Install files and dependencies
There's no gracefully way to install this project because of how Google Apps Script is setup. But, I have created a process that as painless as possible even if you have never used Google Apps Script before. In this step, we'll install project files and dependencies. All the code needed to run the system resides in [`Code.gs`](https://github.com/swkasica/strava-data/blob/master/Code.gs) and it is dependent upon one library, [Oauth2 library for Google Apps Script](https://github.com/gsuitedevs/apps-script-oauth2).

### Step 2.1: Install source code
First, delete any existing code within the `Code.gs` file in your newly created script project. Second, copy the [raw code in the `Code.gs` file within this repo](https://raw.githubusercontent.com/swkasica/strava-data/master/Code.gs?token=AAWMHRQH6UXF2OV5GCJJREC6XHYII). The raw version will not have any hidden formatting characters in the file. Access the raw version by clicking the raw button when viewing individual file contents.

![GitHub view raw file](https://i.imgur.com/HzH4GjC.png)

The version you copy from will look similar to below. Copy this all of file's contents to your clipboard by pressing `CTRL + A` to select all text and `CTRL + C` to copy it. 

![raw-code-gs-file](https://i.imgur.com/pJgOfec.png)

**Installing from the release**: Instead of getting the code straight from GitHub, you could download the latest release. In this case, just copy-and-paste the contents in `Code.gs` from any text editor used for programming. Do not use a word process application such as Microsoft Word.

Back in your script project, paste the text directly into the `Code.gs` file.

![script project code.gs](https://i.imgur.com/dMeIYqr.png)

### Step 2.2: Install libraries
This project only uses one dependency, the [Oauth2 library](https://github.com/gsuitedevs/apps-script-oauth2) developed by Google for Google Apps Script projects. This library performs all the "handshaking" necessary to securely fetch your data from Strava. To load this library, navigate to "Resources" > "libraries..." in your script project. Load this specific library by pasting its unique library ID: `1B7FSrk5Zi6L1rSxxTDgDEUsPzlukDsi4KGuTMorsTQHhGBzBkMun4iDF`.

![click on libraries](https://i.imgur.com/E3Jw46V.png)

Click the "Version" drop down menu and select the latest version (the one with the highest number). Finish loading this library by clicking "Add" button and then "Save." 

![add-library-thing](https://i.imgur.com/AMnG1k0.png)

### Step 2.3: Enable Advanced Google Services

One last thing to enable is the Google Sheets API, which allows your script project to modify your google sheet. Under "Resources" in the main menu of the script project editor, select "Advanced Google services..." Scroll down the list until you see "Google Sheets API" and switch it to "on."

![google-sheets-api](https://i.imgur.com/lXYQ9kt.png)

We've now installed all the required code files, libraries, and dependencies.

## Step 3: Connect Google Apps Script and Strava
This step will register a Strava API application and authorize your GAS script project to download data from Strava. The OAuth2 library we installed in step 2.3 handles the nitty-gritty aspects of this task, but you will need to perform three key steps: register a Strava API application, define the necessary project properties in the script project, and initiate the authorization "handshake."

### Step 3.1: Register a Strava API application

Each instance of this system requires its own dedicated Strava application. [Strava's API Agreement](https://www.strava.com/legal/api) allows one API application per Strava user account, which is free. If you already have an API application registered, then you may have to create another Strava account. When registering your application, use this guide to filling out these fields:

* *Application Name*: Can be anything
* *Category*: Choose "Data Importer"
* *Club*: Leave this field blank
* *Website*: It must be `https://script.google.com`
* *Application Description*: Can be anything
* *Authorization Callback Domain*: It must be `script.google.com`

Follow Strava's <a href="https://developers.strava.com/docs/getting-started/#account" target="_blank">instructions on setting up your API application</a>. Once your application is registered, note your unique Client Secret and Client ID.

### Step 3.2: Set project properties

The script project needs to know a few key pieces of information about the Strava API application you just registered. This system stores instance-specific, private information as project script properties instead of hard-coded global variables within the source code or requiring individual config files. To set these required project properties, open up the project properties window, which is under "File" > "Project properties." 

![project-properties](https://i.imgur.com/1OlEicE.png)

Within this pop-up window, select the "Script properties" tab. Click the "+ Add row" link to define a new property-value pair. The property *names* must match below exactly and the *values* will be unique to you.

* STRAVA_CLIENT_SECRET: The Client Secret from the Strava Application registered in step 3
* STRAVA_CLIENT_ID: The Client ID from the Strava Application registered in the step 3
* SHEET_ID: The unique Google Sheet ID we recorded in step 1.2

<img src="https://i.imgur.com/qYaVkAV.png" alt="project-properties-menu" width="600px">

Save and return to the code editor view within your script project.

### Step 3.3: Perform the authorization handshake

With all the necessary parameters set, perform the initial authorization handshake. First, select the `establishStravaConnection` function from the "Select function" dropdown on the toolbar. 

![establish-strava-connection-function](https://i.imgur.com/fKVINGg.png)

The function will execute, and a red error message will pop-up:

> Error: Check Logger for authorization URL (line 463, file "Code") Dismiss

This simply means you application is not yet authorized. If your system ever loses its connection to Strava, this error will be thrown in the future. To authorize, navigate to the authorization URL that was printed to the script project's logs. To view these logs, select "View" > "Logs" in the main menu. Next, copy and paste the long URL into a new browser window.

<img src="https://i.imgur.com/t3woxaI.png" alt="auth-url" width="600px">

Authorize your application, making sure that "View data about your public profile (required)" and "View data about your private activities" are both checked. You'll then be redirected to a page that says "Success!" Your script project can now "talk" to Strava to download activity data to your Google Sheet.