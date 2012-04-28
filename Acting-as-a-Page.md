Sometimes, a Facebook user isn't just a Facebook user, she's a Page.  The Graph API makes it straightforward to act for a Page a user manages.

First, get the user to grant your app the manage_pages permission. Then, you can get the Page's access token, and use that to create a new API object:

```ruby
# you can easily get the access token for a single page:
page_info = @user_graph.get_object(page, :fields => "access_token") # pre 1.2beta
# => {"access_token" => page_token, "id" => page_id}
page_token = @user_graph.get_page_access_token(page_id) # 1.2beta and beyond
# => access_token
# (if you don't get access_token, you're missing the manage_pages permission)
@page_graph = Koala::Facebook::GraphAPI.new(page_token) # pre 1.2beta
@page_graph = Koala::Facebook::API.new(page_token) # 1.2beta and beyond

# you can now use @page_graph to do things on behalf of the page
@user_graph.put_connections('some-profile-id', 'feed', :message => 'This is posted as the user')
@page_graph.put_connections('some-profile-id', 'feed', :message => 'This is posted as the page')
# you can also get a list of the user's pages and associated access tokens
# through the accounts connection (if you have manage_pages)
pages = @user_graph.get_connections(user_id, "accounts")
# => [{"name"=>"pageName", "id"=>"pageID", "access_token"=>"PageToken"}, ...other pages...]

# note on permissions: 
#   "The permissions granted by a user to your application will now also be applicable to their pages."
#    see http://developers.facebook.com/docs/reference/api/
```
