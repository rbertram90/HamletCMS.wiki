Blog CMS now allows a blog administrator (with edit settings permission) to change the Smarty teaser template for posts.

This can be a dangerous feature and any errors in this template will cause your blog to throw an error.

## Available variables
 * `$post` see documentation for [class Post](https://github.com/rbertram90/blog_cms/wiki/Post-model) for available attributes.
 * `$config`
 * `$blog_root_url` this is the absolute path to the blog home page without trailing slash.
 * `$blog_file_dir` this is the relative path to access the blog files (such as css, javascript, image files)
 * `$shownumcomments` flag to show comments
 * `$showtags` flag to show tags
 * `$showsocialicons` flag to show share on social media icons
 * `$userIsContributor` flag to determine if the user viewing the page is a contributor to the blog. Note - this will always be `false` when using custom domains.

## Template examples
Read the [Semantic UI](https://semantic-ui.com/) docs to discover how to format content without having to write your own CSS. When adding custom CSS it's best added through the _edit stylesheet_ setting page.

### Formatting dates
`{$post->timestamp|date_format:"%Y/%m/%d"}`

### Social media icons
    {$encodedTitle = rawurlencode($post->title)}
    {$unencodedUrl = "{$smarty.server.REQUEST_SCHEME}://{$smarty.server.SERVER_NAME}{$blog_root_url}/posts/{$post->link}"}
    {$encodedUrl   = rawurlencode($unencodedUrl)}

    <div class="social-icons">
        <a href="https://www.facebook.com/sharer/sharer.php?u={$encodedUrl}" onclick="window.open(this.href, 'height=600,width=400'); return false;" class="ui icon facebook button"><i class="facebook icon"></i></a>
        <a href="https://twitter.com/intent/tweet?url={$encodedUrl}&text={$encodedTitle}" target="_blank" class="ui icon twitter button"><i class="twitter icon"></i></a>
        <a href="mailto:?subject={$encodedTitle}&body={$encodedUrl}" class="ui icon grey button"><i class="mail icon"></i></a>
    </div>