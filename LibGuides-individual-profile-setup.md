These steps will add your ORCID ID and list of Works to your LibGuides profile.

(See [[LibGuides admin setup]] for basic requirements that must be completed first, by someone with Admin privileges on your Springshare sites.)

## Step 1: Add ORCID script to individual profile

This step must be performed by each person with a LibGuides profile. This step can be done by users without full Admin rights.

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

## Step 2: Data cleaning

Some works may be missing citation info, which may cause it to fail to display in the My Works list. Users are encouraged to log into their ORCID profiles at orcid.org and edit citations so that they are up to date.

Check the in-browser javascript console on your LibGuides profile page to see warnings and errors that may help troubleshoot citation data.
