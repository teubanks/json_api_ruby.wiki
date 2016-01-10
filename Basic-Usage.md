JsonApiRuby receives a simple object and returns a JSON API representation of that object. To use, you'll need to create a resource file with attributes and relationships mapped, like so

```ruby
class PersonResource < JsonApi::Resource
  attributes :name, :email, :phone_number
end
```

A `person` object can then be serialized like so:
```ruby
JsonApi.serialize(person)
```

The outputted response might look like:
```javascript
{
  "data": {
    "id": "1",
    "type": "people",
    "attributes": {
      "name": "Sergeant Pepper",
      "email": "spepper@gmail.com",
      "phone": "512-867-5309"
    }
  }
}
``` 
 