Refer to this html file as a basic example of using this script.

https://github.com/AuburnUniversityLibraries/ORCID.js/blob/master/index.html

Note these three fundamental components.

First, script tags in the header for orcid.js (and bibtexParse.js if using BibTex style citations):

    <script src="bibtexParse.js"></script>  
    <script src="orcid.js"></script>

Second, div tags myORCIDLink and myORCIDWorks that start empty but are filled in with ORCID data after the page loads:

    <div id="myORCIDLink"></div>
    ...
    <div id="myORCIDWorks"></div>  
  
Third, script tag that contains "showORCIDProfile" and the user's ORCID number:

    <script>
      showORCIDProfile("XXXX-XXXX-XXXX-XXXX", "myORCIDLink", "myORCIDWorks");
    </script>  

If you're creating a page from scratch that will use these elements, the best practices location for these components are:

* The script tags with src= files belong inside the page's head section
* The empty divs go inside the body section, wherever you want those data elements to appear on the page
* The script with "showORCIDProfile" comes last, e.g. right before the closing body tag
