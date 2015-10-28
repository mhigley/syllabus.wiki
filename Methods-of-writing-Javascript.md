< [Home](https://github.com/mhigley/syllabus/wiki)  
\> [Next](https://github.com/mhigley/syllabus/wiki/Methods-of-writing-Javascript)

1. Inline -  
  Clutter.  
  Separate your markup from the style from the logic.  
  Slower page loading.  

2. Script tags -  
  Separation of concerns.  
  Separates the logic from the markup.  
  Allows the page to load before running any Javascript.  
  Isn't cached in the browser.  

3. External script -  
  No `<script>` tags necessary  
  Called from the *.html page with the `src` attribute in a script tag. e.g.: `<script src="script.js"></script>`  
  Cached by the browser until a change is made e.g.: 304(Not Modified), 200(OK)  

In the past or under certain circumstances, the Javascript has been placed in the head of the document.  
Google Analytics - track visitor information, interactions, time on page, etc...  
Majority of cases, place Javascript at the end of the body