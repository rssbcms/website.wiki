# Spiritual Link Production

Formatting for Spiritual Link articles is done with [Markdown](https://guides.github.com/features/mastering-markdown/).

**Spiritual Link Sevadars**
* After the Dera approves an issue, the SL sevadars can preview their formatting at our Markdown [previewer](http://rssb.us/sl/markdown.html) which includes a Markdown editor, instructions and a previewer that uses our website's style sheet. 
* They then email the issue Word file to the SL production team.
* If the SL hub didn't provide a Table of Contents, the SL production team create one following the instructions on our [previewer](http://rssb.us/sl/markdown.html).
* The SL production team create a ticket requesting the web team to add the issue to our website and attach all files received.
* They then save the articles as UTF8 text files with an .md extension. File names would be in the format: yyyy-mm-##.md (where ## is the article number) and yyyy-mm-toc.md for the Contents. 
* They drag and drop to upload the .md files into our [SL](https://github.com/rssbcms/website/sl) directory. They upload images to our SL [image](https://github.com/rssbcms/website/sl/images) directory.

**Web Sevadars**
* The web sevadars would create a file for each article in the format yyyy-mm-##.html with a link to the article and Contents .md file and add the RSSB and Spiritual link header and footer codes. 
* They should not touch the files uploaded by the SL sevadars. Please let them make any required changes to their articles after getting Dera approval.
* They would create an issue file (for downloading/printing) at yyyy-mm.html that links to each article's .md file and the toc.md file. 
* The recommended way to create the above files is to make a copy of the previous month's files and change the date.
* They would update the titles archive page at sltitles.html. Add the new article links to our Excel spreadsheet, sort by title, then copy and paste into the HTML file. 
* On the first of the month they go live by changing the include file code on sprituallink.html to display the new table of contents page at yyyy-mm-toc.html. 
* They then close the ticket opened by the SL sevadars as completed.

**Notes**
* Markdown [cheatsheet](https://beegit.com/markdown-cheat-sheet) 
* Free Markdown [desktop](https://www.slant.co/topics/1852/~markdown-editors-for-windows) editors.
