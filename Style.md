# Website style sheet

**Tags**
1. &lt;h2&gt; for page headings. This should be the same as the menu or hyperlink leading to the page.
1. &lt;p&gt; for paragraphs
1. &lt;br&gt; after paragraph heads and 100% width images
1. &lt;b&gt; for paragraph, table, and list headings
1. &lt;i&gt; for titles, foreign language words, quotations
1. &lt;ul&gt;&lt;li&gt; for lists
1. Convert the satsang schedules spreadsheet the Dera provides to an image file since tables don't display properly on phones. 
1. &lt;div&gt; for anything you want to display in columns.
1. &lt;hr&gt; between articles
1. &lt;video controls src="" poster=""&gt;&lt;/video&gt; or &lt;div class="embed-responsive embed-responsive-16by9"&gt;&lt;iframe class="embed-responsive-item" src="https://www.youtube.com/embed/zpOULjyy-n8?rel=0" allowfullscreen&gt;&lt;/iframe&gt;&lt;/div&gt;
1. &lt;audio controls src=""&gt;&lt;/audio&gt;
1. Poetry and quotations: &lt;blockquote&gt;&lt;/blockquote&gt;. Use &emsp; for hanging indents, if requested.
1. Quotation sources: &lt;sub&gt;&lt;/sub&gt;

**Classes**
1. &lt;img class="p25 or p33 or p50 " where p=%; class="float-right or float-left"' &lt;div class="img-thumbnail" if caption
1. No special effects (e.g. shadow) in photo files. We apply effects from our style sheet.
1. Two column layouts - Use: &lt;div class="row"&gt;&lt;div class="col-sm-3"&gt;&lt;/div&gt;&lt;div class="col-sm-9"&gt;&lt;/div&gt;&lt;/div&gt; We can change the md-# where the row adds up to 12 columns. See https://getbootstrap.com/docs/4.0/layout/grid/
1. For images: mr-auto class will increase the horizontal space (gutter) between items. A space character after an &lt;img will add a vertical space between items
1. Boxed lists: &lt;div class="list-group"&gt;&lt;ul&gt;&lt;li class="list-group-item list-group-item-action list-group-item-secondary"&gt;
1. Indents: &lt;p class="px-4"&gt;
1. Popup windows example (from home page):
 &lt;a href="#" data-toggle="modal" data-target="#myModal" title="Baba Gurinder Singh"&gt;Baba Gurinder Singh&lt;/a&gt;
 &lt;div aria-hidden="true" aria-labelledby="myLargeModalLabel" class="modal fade bd-example-modal-lg" id="myModal" role="dialog" tabindex="-1"&gt;
 &lt;div class="modal-dialog modal-lg"&gt;
  &lt;div class="modal-content"&gt;
  &lt;div class="modal-header"&gt;
  &lt;h5 class="modal-title"&gt;Baba Gurinder Singh&lt;/h5&gt;&lt;button aria-label="Close" class="close" data-dismiss="modal" type="button"&gt;&lt;span aria-hidden="true"&gt;&times;&lt;/span&gt;&lt;/button&gt;
  &lt;/div&gt;
  &lt;div class="modal-body"&gt;
  &lt;div class="col-md-5"&gt;&lt;img class="img-fluid" src="/images/GSD-Portrait-300px.jpg"&gt;&lt;/div&gt;
  &lt;/div&gt;
  &lt;/div&gt;
 &lt;/div&gt;
 &lt;/div&gt;

**Case**
1. Title case for headings. That is capitalize the first letter of long words. No all caps.

**Miscellaneous**
1. Please avoid using other tags, classes, styles (especially fixed width/height which interfere with mobile display) until we add them to this style sheet
1. More information on Bootstrap classes: http://getbootstrap.com/. 
1. Cheat sheet: https://bootstrapcreative.com/resources/bootstrap-4-css-classes-index/
1. Cleanup HTML so it's readable; e.g. https://www.10bestdesign.com/dirtymarkup/. 
1. To test your page, display it on your phone or reduce your PC browser to phone width.
1. Do not correct the text (e.g. spelling, grammar, punctuation) without the Dera's permission.
1. Do not turn image files into text or retype anything without the Dera's approval of the text.
1. Start each file with our header code
1. End each file with our footer code
1. When creating a new file, save it as UTF-8 character set.
1. Store original copies of everything the Dera sends by attaching them to the ticket you create. They may request those back for proof reading.

**Web Page notes**
1. Shabads: When you receive new shabads, add them to the Newly Added Shabads section in alphabetic order, enable the <a> tag and make the heading black. Also, add them to the Collection 2 section in alphabetical order. You can do that by adding them to our Shabads spreadsheet, sorting by shabad title, then pasting the links onto the web page. After three months remove the shabads from this section and make the heading light gray and disable the <a> tag.
1. Satsang Schedules: When you receive a new schedule from the Dera, turn it into a JPG and over-write the JPG it is replacing. This allows the schedule to display a maximum size on all devices. It also avoid retyping which we are not allowed to do. Also, upload a PDF copy of the schedule, over-writing the PDF it replaces.