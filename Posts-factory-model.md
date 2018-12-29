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

### incrementUserView($postid, $userip, $updatedviewcount)

### recordUserView($postid, $userip)

### autosavePost($postID, $data)

### removeAutosave($postID)

### autosaveExists($postID)

### getAutosave($postID)
