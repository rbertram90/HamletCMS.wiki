Hooks are used to inject content into different core parts of the system.

To use a hook add a public function into the main module php file ([module_name].php) with the function name matching the hook name. Hook parameters are passed in a single function argument as an array.

## Core hook list
Parameters preceded with ampersand (&) are passed by reference.

### dashboardCounts
* blogID
* &counts

### onGenerateMenu
* id 
* &menu

### dashboardPanels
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