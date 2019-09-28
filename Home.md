Welcome to the HamletCMS wiki!

## Concept
HamletCMS is a multi-dimentional content management system:

### Level 1 - Website front-end
This is the big umbrella for which all blogs sit under, there is a basic structure in place to help build pages for this website but you are left to your own devices. An understanding of PHP and [Smarty templates](https://www.smarty.net/documentation) is required to produce content for this site (see: [Creating website pages](https://github.com/rbertram90/blog_cms/wiki/Creating-website-pages)). Although some examples are provided, dynamic content will need custom development.

### Level 2 - CMS
Sitting behind the website is the CMS where those with an account can log in and create blog content using a web interface. Login is accessible from [www.your-domain.com]/cms

### Level 3 - Blog front-end
Each blog created within the CMS has it's own URL (by default this is [www.your-domain.com]/blogs/[random 10 digit ID]). The front page to each blog lists summarised posts, currently fixed to paginated results (though this may change), in chronological order using a fully customisable template. Visitors can then click through to read the full post.

## Architecture
The code is broken down into modules, some which can optionally be disabled. See [Creating modules](https://github.com/rbertram90/blog_cms/wiki/Creating-modules) for details. The system follows MVC structure and utilises code i've seperated out in the [core repository](https://github.com/rbertram90/core).

## Features
- Create many blogs
- Create blog content using Markdown
- Automatic thumbnails for images
- Highly customisable blog settings
- Configurable post and blog templates
- Invite other users to contribute to your blog
- Use custom domain names with a blog

![Functionality map](https://github.com/rbertram90/HamletCMS/wiki/HamletCMS_functionality_map.svg)

## Current status
HamletCMS has always been a hobby project, I welcome feedback / suggestions / contributions from others who want to get involved. Under active development, not recommended for production use, has NOT been through rigourous testing & API's are not finalised. If it ever gets used by anyone else then great, but in reality you would be better off choosing a well established CMS such as WordPress or Drupal to name a couple!