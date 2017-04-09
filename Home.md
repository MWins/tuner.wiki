Welcome to the tuner wiki!



> The important thing is that the tool needs to be able to run offline in the browser and not utilize any backend whatsoever.

What's the point? It isn't going to be a Static Site Generator, it's a page customization tool. To build a customization tool, something with data binding should make it easier to accomplish. vue.js and probably less.js would be the first things I'd test. less.js since it can compile css in the browser (not recommended usage but it does work). 

Course I'd probably skip all of that and dig up a page I wrote years ago for customizing elements on a page. It was in plain javascript and IIRC it was a few hours of  work using plain javascript. If I were to tackle it today, would be some major changes in how it's structured. I'd start by identifying page wide options versus single element options and the options would be defined in JSON. 

\* edit : Problem area will be saving the configuration. Could use local storage but will still have to write it so that data could be loaded.

\* edit 2 ( had 5 minutes while the truck warms up) -

Determine the base style and if multiple options exist for this base style. Elected to call this a '**theme**' for the page. Could be as simple as light,dark. Could just be assumed which is obviously the easier route for the developer. Theme sets the base for the entire page and would include obvious color choices, typography etc. 

Need to determine if the user will be allowed to add sections to the page or just edit content. Adding sections is more work obviously. 

Multiple things could go next so don't assume order to the following : 

**Layout** - how many and what types of layout are provided. How to maintain content between layout switches without losing customization is going to be difficult. 

Styling by element, section, or page (already covered). What is presented as an option determines amount of effort. 

**Sections** - base color options, background images, font size, font family, etc.  

elements within a section presents the problem of scope. If within a section and a headline is modified, does it apply to that element on the entire page or just within the section or just this specific selected element. Conveying this to the user is key. 

**Color** - how is this presented to the user? Do they get a color picker or is it data entry (need to show the color if data entry)? How would a palette be presented to the user ? Color scheme naming is important and the user skill level would dictate terminology used. 

**typography** - obvious stuff, font-size,font-family,line-height, etc. Do you present some type of scale which users can select to use preset options? 

**images** - how to include these if the page has to be 'saved' to be viewed elsewhere is a major issue.

**UI elements** - buttons , tables,lists, have to determine if you rather give them preset options or ability to customize and to what level. Also, what's required. 

**Anchor/Nav** - Being a single page, can users define anchor links or are they auto generated ?


**Inline elements** - Does a theme define the inline elements like strong,emphasis, code, blockquote,etc or are they presented on  a sectional basis or per element.


Sections - these should include the  basics plus specific additions based on use case.

* header
* logo/branding
* CTA
* footer
* article
* pitch or lede
* nav/menu
* aside/sidebar (if applicable)





And here's how not to do it, found the old code from 2011. https://mwins.github.io/tuner/

Also is an attempt at making an inspector using jquery : https://mwins.github.io/tuner/inspector.html



