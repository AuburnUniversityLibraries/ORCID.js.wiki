This walkthrough will help you set up the basic requirements to enable ORCID profiles on LibGuides.

First, refer to this index.html example which serves as a barebones "Hello World" style demo:

https://github.com/AuburnUniversityLibraries/ORCID.js/blob/master/index.html

Note these three fundamental components:

* script tags in the header for orcid.js (and bibtexParse.js if using BibTex style citations)
* div tags myORCIDLink and myORCIDWorks that start empty but are filled in with ORCID data after the page loads
* script tags that contain "showORCIDProfile" and the user's ORCID number

If you're creating a page from scratch that will use these elements, the best practices location for these components are:

* The script tags with src= files belong inside the page's head section
* The empty divs go inside the body section, wherever you want those data elements to appear on the page
* The script with "showORCIDProfile" comes last, preferably right before the closing body tag

This ORCID script can be used on third party sites that allow adding js and html customizations in those page sections.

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

## Step 4: Add ORCID script to individual pages

The final step must be performed by each person with a LibGuides profile. In order to display the works on a profile, the startup script containing that user's ORCID ID must be added. This step can be done by users without full Admin rights.

In the Springshare configuration screens:

* Choose LibApps from the top-left dropdown
* Click "My Profile" at the top Admin nav
* Under the "Widgets" section at the bottom of this page, click the link next to "Other Widget Code"

Paste this script into the "Other Widget Code" section:

    <div id="myORCIDLink"></div>
    <script>
      showORCIDProfile("XXXX-XXXX-XXXX-XXXX", "myORCIDLink", "myORCIDWorks");
    </script>

Be sure to edit in the correct ORCID number to replace the XXXX's. Then click the Blue Check button to save.

Now when viewing your LibGuides profile you'll see publications under your "My Works" section as pulled from citations listed at ORCID. Also the ORCID icon, ID, and link will appear inside the profile_box section (usually below the profile image).

## Step 5: Data cleaning

Some works may be missing citation info, which may cause it to fail to display in the My Works list. Users are encouraged to log into their ORCID profiles at orcid.org and edit citations so that they are up to date.

Check the in-browser javascript console on your LibGuides profile page to see warnings and errors that may help troubleshoot citation data.

# Caveats

This system uses ORCID's public API. No special developer access is required. However there is a traffic/usage limit for the public API. It's not recommended that this Works listing be used on a page that receives heavy traffic!

There are many citation styles supported by ORCID besides plain/freeform text and BibTex. If your librarians prefer a different format, additional or alternate scripts will be required.

Our solution is a barebones script for displaying ORCID Works. Note that ORCID offers APIs for several data sets besides Works/Publications. Many additional and robust solutions can be found at ORCID's github: https://github.com/ORCID/