To retrieve the posts of a facebook page you can do following:

```ruby
client = Koala::Facebook::API.new(token)
posts  = client.get_connection(<page_id>, 'posts', fields: ['from', 'message', 'created_time', 'name', 'full_picture', 'source'])
```

Imagine you also need the picture of an post author and you don't want to make a separate graph call for every post to retrieve it. You can use a nested field for it:

```ruby
client = Koala::Facebook::API.new(token)
posts  = client.get_connection(<page_id>, 'posts', fields: ['from{id, name, picture}', 'message', 'created_time', 'name', 'full_picture', 'source'])
```