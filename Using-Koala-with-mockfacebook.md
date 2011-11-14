Ryan Barrett's [mockfacebook](http://code.google.com/p/mockfacebook/) is a standalone HTTP server that implements Facebook's FQL and Graph API, providing an easy and useful way to run your unit and integration tests against a realistic Facebok interface.

Using Koala with mockfacebook is easy -- just add the following snippet to your spec_helper:

[ruby]
module Koala
  module HTTPService
    def self.server(options = {})
      "http://localhost:8000"
    end
  end
end
[/ruby]

You can wrap that block in appropriate conditionals if you want to be able to toggle between live and mocked responses, like so:

[ruby]
if ENV["MOCK"] # or however you want to do this
  module Koala...
end
[/ruby]

**Important note**: mockfacebook does not yet support the complete Facebook API; check out the documentation for a list of available features.
