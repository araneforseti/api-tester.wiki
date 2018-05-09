# Current Builtin Methods

* GET
* POST

# Using Methods

Methods define functionality which an endpoint can use. They consist of a url, a verb, request definition, and response definition.

Example define in code:
```ruby
require 'tester/definition/methods/api_get'

get_sheets = ApiGet.new "www.your-api-hostname.com/api/v1/endpoint"
            get_sheets.request = Request.new
            get_sheets.expected_response = Response.new(200).add_field(ObjectField.new("object")
                .with_field(Field.new "id")
                .with_field(Field.new "name"))
```

# Custom Methods

If the builtin GET and POST do not cover your needs, you can create your own. They simple have to follow the ApiMethod interface:
```ruby
class NewApiMethod
  def verb
    YourVerbDefinitionHere
  end

  def call body_params={}, request_params={}
    call_method
  end
end
```