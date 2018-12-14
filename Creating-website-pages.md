The 'website' is a collection of brochure pages which sits in-front of the CMS and individual blogs.

## Adding a new page
1. Add a public function to `/app/modules/Website/src/controller/Site.php`
2. Name the function the same as the url path - so for an about page (example.com/about) the function should be called 'about'
3. _Note: the terms 'blogs', 'cms' and 'api' are already used so don't use them!_
4. Call `$this->response->write('<template-path>', 'Website');` to output a smarty file (see full response documentation)
5. Create the smarty template file under `/app/modules/Website/src/templates`
6. _Note: by default semantic UI is included_