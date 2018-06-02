# Our Tech Stack

We use the following technologies:
* The overall concept: https://jamstack.org/best-practices/
* The idea is to use the best available technologies in the simplest possible manner.
* Our mobile style sheet is Bootstrap: https://getbootstrap.com/docs/4.0/getting-started/introduction/
* Formatting for Spiritual Link articles is done with Markdown: https://guides.github.com/features/mastering-markdown/
* Our Content Management System, Wiki, Project and Issue Tracking is done via our Github account: https://github.com/rssbcms/website
* Our static website generator is Jekyll: https://jekyllrb.com/docs/home/ Jekyll is built into Github. It generates HTML from our .md files and adds headers and footers to our HTML files.
* We deploy to the cloud via https://www.netlify.com/docs/  Netlify uses Jekyll to creates a preview site when we change webpages at Github. After the Dera approves the changes, it deploys the new pages to Amazon S3 with Google and Rackspace Cloud as auto fail overs. It then updates the caches at multiple Content Distribution Networks (CDN). The CDNs then serve the content from local servers around the world and provides a firewall for DOS or hacking attacks. Netlify can also provide SSL, login management, serverless form submissions and microservices via Amazon Lamda.


