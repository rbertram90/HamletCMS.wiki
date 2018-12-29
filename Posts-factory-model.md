## Initialisation
Factory models should be initialised through the BlogCMS class, this ensures there is only ever one instance of the class:

    $postsModel = BlogCMS::model("rbwebdesigns\blogcms\BlogPosts\model\Posts");
    
    $postsModel->getPostById(17);

See [Post model](https://github.com/rbertram90/blog_cms/wiki/Post-model) for documentation on the data model for individual blog posts.

This class extends rbwebdesigns\core\RBFactory - see the [wiki documentation for RBFactory](https://github.com/rbertram90/core/wiki/RBFactory) for more information.

## Public methods

### getPostById(int $postID)
returns a single blog post where ID matches

### getPostByURL(string $link, int $blogID)
returns a single blog post where link field matches

### getLatestPost(int $blogID)
returns the latest (published) blog post for a blog

### getNextPost(int $blogID, int $currentPostTimestamp)
returns the next post in chronological order after supplied timestamp

### getPreviousPost(int $blogID, int $currentPostTimestamp)
returns the previous post in chronological order before supplied timestamp

### search(int $blogID, string $searchterm)
returns posts matching free text search term and blog ID

### countPostsOnBlog($blogID, $incDrafts = false, $incfutures = false)
returns a blog post count

### getPostCountByUser($blogID)
returns how many posts each contributor to a blog has made with the last post date

### getAllPostsOnBlog(int $blogID, bool $drafts=0, bool $future=0)
returns all the posts on a blog

### getPostsByBlog(int $blogID, int $page=1, int $num=10, bool $drafts=0, bool $future=0, string $sort='')
returns selection of posts on a blog

### getRecentPosts(array $blogs, int $daysSincePostLimit=7)
returns the posts for multiple blogs within a number of days - this is made for a users news feed

### createPost(array $newValues)
creates a new post with values supplied in array

### clonePost(int $postID)
clones a post with ID provided

### updatePost(int $postid, array $newValues)
updates the values in database for a post

### createSafePostUrl(string $text)
converts title into a url (stripping non alphanumeric characters)

### countAllTagsByBlog(int $blogid, string $sortby='text')
returns a grouped count of all tags belonging to posts on the blog

### getAllTagsByBlog(int $blogId)
returns a list of all tags that have been added to posts on a blog

### getBlogPostsByTag(int $blogid, string $ptag)
returns a lists of posts tagged with specified tag

### getViewsByPost($postid)
Returns list of users (IP addresses) that have viewed a blog post

### incrementUserView(int $postid, string $userip)
Increments the tally of page views for a blog post + IP address

### recordUserView(int $postid, string $userip)
creates a new record in the user views table

### autosavePost(int $postID, array $data)
Creates or updates an automatically saved blog post - could be previously saved post or completely new

### removeAutosave(int $postID)
Remove an automatically saved blog post

### autosaveExists(int $postID)
Check if an automatically saved blog post exists

### getAutosave(int $postID)
Get automatically saved data for a blog post