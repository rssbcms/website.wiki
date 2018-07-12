# Website style sheet

**Tags**
1.         <h2> for page headings. This should be the same as the menu or hyperlink leading to the page.
1.         <p> for paragraphs
1.         <br> after paragraph heads and 100% width images
1.         <b> for paragraph, table, and list headings
1.         <i> for titles, foreign language words, quotations
1.         <ul><li> for lists
1.         <table> for satsang schedules only. Otherwise, tables don't display properly on phones.Convert them to <div>.
1.         <div> for anything you want to display in columns.
1.         <hr> between articles
1.         <video controls src="" poster=""></video>  or <div class="embed-responsive embed-responsive-16by9"><iframe class="embed-responsive-item" src="https://www.youtube.com/embed/zpOULjyy-n8?rel=0" allowfullscreen></iframe></div>
1.         <audio controls src=""></audio>
1.  Poetry and quotations: <blockquote></blockquote>. Use &emsp; for hanging indents, if requested.
1. Quotation sources: <sub></sub>

**Classes**
1.         <table class="table table-responsive table-hover"><thead class="thead-light">
1.         <img class="p25 or p33 or p50 " where p=%; class="float-right or float-left"' <div class="img-thumbnail" if caption
1.             No special effects (e.g. shadow) in photo files.
1.         Two column layouts - Use: <div class="row"><div class="col-sm-3"></div><div class="col-sm-9"></div></div> [Note: Each row needs to add up to 12}
1.             We can change the md-# where the row adds up to 12 columns. See https://getbootstrap.com/docs/4.0/layout/grid/
1.             For images: mr-auto class will increase the horizontal space (gutter) between items. A space character after an <img will add a vertical space between items
1.         boxed lists: <div class="list-group"><ul><li class="list-group-item list-group-item-action list-group-item-secondary">
1.         indents: <p class="px-4">
1.         popup windows example
            <a href="#" data-toggle="modal" data-target="#myModal" title="Baba Gurinder Singh">Baba Gurinder Singh</a>
            <div aria-hidden="true" aria-labelledby="myLargeModalLabel" class="modal fade bd-example-modal-lg" id="myModal" role="dialog" tabindex="-1">
                <div class="modal-dialog modal-lg">
                    <div class="modal-content">
                        <div class="modal-header">
                            <h5 class="modal-title">Baba Gurinder Singh</h5><button aria-label="Close" class="close" data-dismiss="modal" type="button"><span aria-hidden="true">&times;</span></button>
                        </div>
                        <div class="modal-body">
                            <div class="col-md-5"><img class="img-fluid" src="/images/GSD-Portrait-300px.jpg"></div>
                        </div>
                    </div>
                </div>
            </div>

**Case**
1.         Title case for headings. That is capitalize the first letter of long words. No all caps.

**Miscellaneous**
1.         Please avoid using other tags, classes, styles (especially fixed width/height which interfere with mobile display) until we add them to this style sheet
1.         More information on Bootstrap classes: http://getbootstrap.com/. 
1.         Cheat sheet: https://bootstrapcreative.com/resources/bootstrap-4-css-classes-index/
1.         Cleanup HTML so it's readable; e.g. https://www.10bestdesign.com/dirtymarkup/. No HTML in the database; put it in the PHP file.
1.         To test your page, display it on your phone or reduce your PC browser to phone width.
1.         Do not correct the text (e.g. spelling, grammar, punctuation) without the Dera's permission.
1.         Do not turn image files into text without the Dera's approval of the text.
1.         Start each file with our header code
1.         End each file with our footer code
1.         When creating a new file, save it as UTF-8 character set.
1.         Store original copies of everything the Dera sends by attaching them to the ticket you create. They may request those back for proof reading.