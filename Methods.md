# Supported Methods

As api-tester uses RestClient under the hood, any methods supported by it will be usable

# Using Methods

Methods define functionality which an endpoint can use. They consist of a verb, request definition, and response definition.

Example define in code:
```ruby
require 'tester/definition/method'
require 'tester/definition/response'
require 'tester/definition/request'

expected_response = Response.new(200)
    .add_field(ObjectField.new("object")
    .with_field(Field.new "id")
    .with_field(Field.new "name"))
request = Request.new
get_sheets = Method.new :get, expected_response, request
```