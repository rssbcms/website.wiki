# Our Tech Stack

We use the following technologies:
* We are using a [Jamstack](https://jamstack.org/best-practices/) tech stack. This lets us use the best available technologies in the simplest possible manner.
* Our mobile style sheet is [Bootstrap](https://getbootstrap.com/docs/4.0/getting-started/introduction/).
* Formatting for Spiritual Link articles is done with [Markdown](https://guides.github.com/features/mastering-markdown/). The SL sevadars and code and preview formatting at http://rssb.us/markdown.html which includes a Markdown editor, instructions and a previewer that uses the website's style sheet. They then upload, drag and drop or copy and paste the .md files into our [Website](https://github.com/rssbcms/website/sl) depository. File names would be in the format: yyyy-mm-##.md where ## is the article number. They could also edit articles there. They would create a table of contents page at yyyy-mm-toc.md. 
* The web team would create a file for each article in the format yyyy-mm-##.html with a link to the article and TOC .md file and add the RSSB and Spiritual link header and footer codes. They would create a yyyy-mm-toc.html that links to yyyy-mm-toc.md and a yyyy-mm.html that links to each article .md file and the toc.md file. They would update the titles archive page at sltitles.html. On the first of the month we go live by changing the include file code on sprituallink.html to display the new table of contents page at yyyy-mm-toc.html. 
* To format in Markdown offline, see [cheatsheet](https://beegit.com/markdown-cheat-sheet) or use a free [desktop](https://www.slant.co/topics/1852/~markdown-editors-for-windows) program.
* Our Content Management System, Wiki, Project and Issue Tracking is at [Github](https://github.com/rssbcms/website) See [documentation](https://guides.github.com/). When you receive a request to create/change a page, please create an issue ticket and attach all files (.doc, .md, .jpg) received.
* Any sevadar who needs access to our CMS needs to first create a personal free github account. Someone with admin privileges then [authorizes](https://github.com/rssbcms/website/settings/collaboration) them as a collaborator.
* Our static website generator is [Jekyll](https://jekyllrb.com/docs/home/). Jekyll is built into Github. It generates HTML from our .md files and adds headers and footers to our HTML files.
* We deploy to the cloud via [Netlify](https://www.netlify.com/docs/). Netlify uses Jekyll to create a preview site when we edit webpages at Github. After the Dera approves the changes, it deploys the new pages to [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/dev/Welcome.html) with [Google](https://firebase.google.com/) and [Rackspace](https://www.rackspace.com/en-us/cloud) Cloud as auto fail overs. It then updates the caches at Amazon Cloudfront with multiple [Content Distribution Networks](https://www.globaldots.com/content-delivery-network-explained/) as fail overs. The CDNs then serve the content from local servers around the world and provide a firewall for DOS or hacking attacks. Netlify can also manage SSL, logins, serverless form submissions and microservices via Amazon Lamda where needed.
* The website template resides in header.html and footer.html. Changes made to those will instantly reflect on every page of the website. We Add them to the top and bottom of each page as follows: 
"---
---"
{% include_relative header.html %}
Content here
{% include_relative footer.html %}
The "---" tells Jekyll to process the include commands so we add it to both the .html and the .md files.
* The Gemfile with the contents: 
source "https://rubygems.org"
gem 'jekyll', '~> 3.8.2'
...tells Netlify to use Jekyll as our static website generator. We could switch at any time to another [static website generator](https://www.staticgen.com), add it to this file and tell Netlify to use that instead.
* Pingdom checks our website response speeds every minute. For a performance summary see our [status](http://stats.pingdom.com/9tlb3f0srxh6/4493850/history) page. If the website were to go offline, Pingdom will email Kamal.
* We host our videos at [Vimeo](https://vimeo.com/).
* We host our [book store](http://scienceofthesoul.org/) at [Volution](http://volution.com).
* We host our satsanghar maps at [Google](https://www.google.com/maps/about/mymaps/).
* We host our DNS with our domain registrar [One & One](https://www.1and1.com/login).


