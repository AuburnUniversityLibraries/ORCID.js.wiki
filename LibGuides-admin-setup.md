This walkthrough will help you set up the basic requirements to enable ORCID profiles on LibGuides.

Before performing these steps, we recommend reviewing the basics of how the script is set up on a barebones html page: [[Basic Example]]

This ORCID script can be used on third party sites that allow adding js and html customizations in those page sections. In this example we'll install the requirements on LibGuides for use on profile pages.

# LibGuides setup

## Step 1: Download scripts

First download a copy of the javascript files you'll need. The main script is orcid.js:

https://raw.githubusercontent.com/AuburnUniversityLibraries/ORCID.js/master/orcid.js

If your citations use BibTex formatting, you'll also need this file:

https://raw.githubusercontent.com/ORCID/bibtexParseJs/master/bibtexParse.js

## Step 2: Upload scripts to LibGuides

ORCID and LibGuides

You'll need to be logged into the Springshare Admin screens to make these changes.

* Set the top-left dropdown to LibGuides
* Admin dropdown at the top of the page
* Look & Feel
* click the tab Custom JS/CSS
* expand the section "Upload Customization Files" at the bottom of this page

Use the "Upload New File" button to upload orcid.js (and bibtextParse.js if desired).

This puts a copy of these javascript files in the LibGuides cloud servers, which can now be included in your pages. Copy the "Include Code / URL" provided after uploading your files, which will look something like this:

    <script type="text/javascript" src="//libapps.s3.amazonaws.com/sites/XXXX/include/orcid.js"></script>

Next, while still on the Look & Feel page, click to expand the above "Custom JS/CSS Code" section. Customizations added here go inside the head tag across LibGuides pages.

Paste the "Include Code / URL" at the bottom of this section, then click the Save button.

## Step 3: Add Works section to the Profile page layout

Next we'll add the placeholder Works section to the LibGuides profile pages.

* While still on the LibGuides - Admin - Look & Feel page
* click the tab "Page Layout"
* choose "Profile"
* click to expand the section "Customize Profile Page Templates"
* choose a profile page template from the dropdown

If the System Default style is the only one available, you'll likely want to save the following changes as a New template (so you can revert if needed).

The current default style for LibGuides profiles has a three-column mode. We chose to place our ORCID Works section in the middle column. Add this code inside the div with id="col2"

    <h2>My Works</h2>
    <div id="myORCIDWorks"></div>

Then click "Save as a NEW template" (if you haven't already created a new template).

Next, to enable this new template, expand the above "Layout Options for Profile Page". Choose the new template from the dropdown and click Save.

Now, each LibGuides profile will show a blank "My Works" section.

## Step 4: Scripts uploaded for each profile

Each user with a public profile will now need to add a script to their page to take advantage of the My Works section.

See [[LibGuides individual profile setup]]

# Caveats

This system uses ORCID's public API. No special developer access is required. However there is a traffic/usage limit for the public API. It's not recommended that this Works listing be used on a page that receives heavy traffic!

There are many citation styles supported by ORCID besides plain/freeform text and BibTex. If your librarians prefer a different format, additional or alternate scripts will be required.

Check the in-browser javascript console on your LibGuides profile page to see warnings and errors that may help troubleshoot citation data.

Our solution is a barebones script for displaying ORCID Works. Note that ORCID offers APIs for several data sets besides Works/Publications. Many additional and robust solutions can be found at ORCID's github: https://github.com/ORCID/