This walkthrough will help you set up the basic requirements to enable ORCID profiles on LibGuides.

First, refer to this index.html example which serves as a barebones "Hello World" style demo:

https://github.com/AuburnUniversityLibraries/ORCID.js/blob/master/index.html

Note these three fundamental components:

* script tags in the header for orcid.js (and bibtexParse.js if using BibTex style citations)
* div tags that start empty but are filled in with ORCID data after the page loads
* script tags that contain "showORCIDProfile" and the user's ORCID number

If you're creating a page from scratch that will use these elements, the best practices location for these components are:

* The script tags with src= files belong inside the page's head section
* The empty divs go inside the body section, wherever you want those data elements to appear on the page
* The script with "showORCIDProfile" comes last, preferably right before the closing body tag

This ORCID script can be used on third party sites that allow adding js and html customizations in those page sections.

# LibGuides setup

## Step 1: Download scripts

First download a copy of the javascript files you'll need.

https://raw.githubusercontent.com/AuburnUniversityLibraries/ORCID.js/master/orcid.js

If your citations use BibTex formatting, you'll also need this file:

https://raw.githubusercontent.com/ORCID/bibtexParseJs/master/bibtexParse.js

## Step 2: Upload scripts to LibGuides

ORCID and LibGuides

You'll need to be logged into the LibGuides Admin screens to make these changes.

* Under Libguides,
* Admin dropdown at the top of the page
* Look & Feel
* click the tab Custom JS/CSS
* expand the section "Upload Customization Files" at the bottom of this page

Use the "Upload New File" button to upload orcid.js (and bibtextParse.js if desired).

This puts a copy of these javascript files in the LibGuides cloud servers, which can now be included in your pages. Copy the "Include Code / URL" provided after uploading your files, which will look something like this:

> <script type="text/javascript" src="//libapps.s3.amazonaws.com/sites/XXXX/include/orcid.js"></script>

Next, while still on the Look & Feel page, click to expand the above "Custom JS/CSS Code" section. Customizations added here go inside the head tag across LibGuides pages.

Paste the "Include Code / URL" at the bottom of this section, then click the Save button.

## Step 3: Add Works section to the Profile page layout



