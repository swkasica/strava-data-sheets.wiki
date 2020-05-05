You can replicate this system using your own Strava data without getting into the gritty parts of the Google Apps Script (GAS) code.

## Step 1: Create the spreadsheet and script project
The first step is to create a dedicated Google Sheet with an associated GAS script project.

**Step 1.1**: Create a new, blank Google Sheet for this project, don't choose any template.

![create-blank-google-sheet-project](https://i.imgur.com/c71PBha.png)

**Step 1.2**: Give the spreadsheet any title you want. Note the sheet ID located at the end of the URL, this string of letters and numbers is unique to every sheet and is located in the URL between the `d/` and the `/edit`. Copy-and-paste this ID in a text document for later.

![sheet-id](https://i.imgur.com/YmWMFeX.png)

In this example, the sheet id is: `1Nx2arM59N5kNRU4i8P6Kohip4DEhO4unyoAS0lHoJBE`

**Step 1.3**: Open the script editor in the toolbar, under "Tools" > "Script editor."

![script-editor-menu](https://i.imgur.com/b9XC5jf.png)

**Step 1.4**: Title the project the same name as your sheet and delete all the text in this `Code.gs` file.

![script-editor-menu](https://i.imgur.com/zrp6TAs.png)

We've now created a spreadsheet to house Strava data and a script project to run everything.

## Step 2: "Install" files and dependencies
There's no gracefully way to install this project because of how Google Apps Script is setup. But I've tried to create a process that as painless as possible if you've never used Google Apps Script or even JavaScript before. In this step, we'll install project files and dependencies by copying and pasting [`Code.gs`](https://github.com/swkasica/strava-data/blob/master/Code.gs) into your script project and adding the [Oauth2 library for Google Apps Script](https://github.com/gsuitedevs/apps-script-oauth2).

**Step 2.1**: "Install" code by first copying the [raw code in `Code.gs`](https://raw.githubusercontent.com/swkasica/strava-data/master/Code.gs?token=AAWMHRQH6UXF2OV5GCJJREC6XHYII) to your clipboard by pressing `CTRL + A` on the keyboard to select all the text and `CTRL + C` to copy it. If you downloaded the source code, any code editor will work file. Don't use Microsoft Word or Google Docs. If you're getting the code straight from GitHub, you copy and paste the raw version of the file, which does not have any special formatting characters. Access the raw version by clicking the raw button when viewing individual file contents.

![GitHub view raw file](https://i.imgur.com/HzH4GjC.png)

![](https://i.imgur.com/pJgOfec.png)

**Step 2.2**: Back in your script project, paste the text directly into the `Code.gs` file. 

![script project code.gs](https://i.imgur.com/dMeIYqr.png)

**Step 2.3**: This project only uses one dependency, the Oauth2 library developed by Google for Google Apps Script projects. This library performs all the "handshaking" necessary to securely get your data from Strava to Google Sheets. 
To load libraries, navigate to "Resources" > "libraries..." to load libraries into Google Apps Script. Load this specific library by pasting its unique library ID: `1B7FSrk5Zi6L1rSxxTDgDEUsPzlukDsi4KGuTMorsTQHhGBzBkMun4iDF`.

![click on libraries](https://i.imgur.com/E3Jw46V.png)

Click the "Version" drop down menu and select the latest version (the one with the highest number). Click "Add." We've now installed all the required code files and library dependencies.

![](https://i.imgur.com/AMnG1k0.png)

## Step 3: Setting up Strava

You need to register your own Strava application to make this system work. Each application is free and it's less work than it seems. Strava has [instructions on this step](https://developers.strava.com/docs/getting-started/#account). When registering your application, use this guide to filling out these fields:

* *Application Name*: Can be anything
* *Category*: Can be anything
* *Club*: Leave this field blank
* *Website*: It must be `https://script.google.com`
* *Application Description*: Can be anything
* *Authorization Callback Domain*: It must be `script.google.com`

Once your application is registered, note your Client Secret and Client ID.

![strava-application](https://i.imgur.com/QidFFJj.png)

### Step 4: Connecting Google Apps Script and Strava

Now we have to tell the GAS script project to talk to Strava. 

**Step 4.1**: Open up the project properties, under "File" > "Project properties." Select the "Script properties" tab.

![project-properties]()

Click "+Add row" to define three property-value pairs. The property names must match below exactly and the values will be unique to you.

* STRAVA_CLIENT_SECRET: The Client Secret from the Strava Application registered in step 3
* STRAVA_CLIENT_ID: The Client ID from the Strava Application registered in the step 3
* SHEET_ID: The unique Google Sheet ID we recorded in step 1.2

**Step 4.2**: To 

Select "authenticate" from the functions menu in the script project and press the play icon to the left.

1. A pop-up window titled Authorization required will appear. Click Review Permissions and choose your Google account. If you get a message that says "This app isn't verified" click "Show Advanced" and click "Go to My Strava Data (unsafe)."

2. Grant the My Strava Data app see, edit, create, and delete permissions and connect to an external service.

