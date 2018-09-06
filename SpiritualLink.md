# Spiritual Link Production

**Spiritual Link Hub Sevadars**
1. After the Dera approves an issue, the SL sevadars will preview their formatting at our Markdown [previewer](http://rssb.us/markdown.html). 
1. The SL sevadar then emails the issue Word file to the SL production team.

**Spiritual Link Production Sevadars**
1. If the SL hub didn't provide a Table of Contents, the SL production team will create one as follows:
## September 2018
#### [A Perfect Devotee](2018-09-01.html)
[One who has purged himself of ego Is like a wish-granting gem. He slanders nobody, hurts nobody, Thinks ill of nobody — His mind is as clear as crystal …](2018-09-01.html)
***
Notes:
* The month heading should just appear once at the start of the Contents.
* The article blurbs should be the same approximate length (150 characters).
* Include the headline, blurb and file name for each article.
* Number the article files in the order they appear on the conntents page (e.g. 01.html, 02.html, etc.).
* You can create the URLs by clicking the link icon (sixth from the right) or by typing [Heading or blurb](URL).
1. The SL production team will create a ticket requesting the web team to add the issue to our website and attach all files received.
1. The SL production team will then save the articles as UTF8 text files with an .md extension. File names will be in the format: yyyy-mm-##.md (where ## is the article number) and yyyy-mm-toc.md for the Contents. 
1. They will drag and drop to upload the .md files into our [SL](https://github.com/rssbcms/website/sl) directory. They will upload images to our SL [image](https://github.com/rssbcms/website/sl/images) directory.

**Website Sevadars**
1. The web sevadars will create a file for each article in the format yyyy-mm-##.html with a link to the article and Contents .md file and add the RSSB and Spiritual link header and footer codes. 
1. They will not change files uploaded by the SL sevadars. Let the SL sevadars make any required changes to their articles after getting Dera approval. (The system tracks who made each change.)
1. They will create an issue file (for downloading/printing) at yyyy-mm.html that links to each article's .md file and the toc.md file. 
1. The recommended way to create the above files is to make a copy of the previous month's files and change the date.
1. They will update the titles archive page at sltitles.html by adding the new article links to our Excel spreadsheet, sort by title, then copy and paste into the HTML file. 
1. On the first of the month they go live by changing the include file code on sprituallink.html to display the new table of contents page at yyyy-mm-toc.md. 
1. They then close the ticket opened by the SL sevadars as completed.

