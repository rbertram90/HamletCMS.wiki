Hooks are used to inject content into different core parts of the system.

To utilise a hook, add a `public` function in a Module.php file within a module's root folder. The function name should match the hook name, parameters are passed in a single argument in an array.

## Core hook list
Parameters preceded with ampersand (&) are passed by reference.

### onGenerateMenu
* id 
* &menu

### dashboardCounts
Top level figures that are shown on the blog dashboard.
* blogID
* &counts

### dashboardPanels
Content shown in the main body of the dashboard.
* blog
* &panels

### onViewEditPost
* type

### onPostCreated
* post

### onPostUpdated
* post

### onPostDeleted
* post (data no longer in database)

### runTemplate
* template (template system name e.g. postTeaser)
* post
* config

### content
* key (what section of content we're generating e.g. userProfile)
* user
* &content

### onAccountLogin
### onAccountCreated
### onAccountUpdated
### onPasswordChanged
### onAvatarChanged
### onPageSettingsUpdated
* blog
### onBlogSettingsUpdated
* blog
### onPostSettingsUpdated
* blog
### onHeaderSettingsUpdated
* blog
### onFooterSettingsUpdated
* blog
### onTemplateChanged
* blog
### onStylesheetUpdated
* blog
### onWidgetsUpdated
* blog