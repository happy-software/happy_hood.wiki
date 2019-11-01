You can upload a neighborhood with the following information:


# House Definition

* = required

- Address* (split into: `street_address`, `zip_code`, `city`, & `state`)
- Bedroom Count(`bedrooms`)
- Bathroom Count (`bathrooms`)
- Square feet (`square_feet`)

You can represent a house as an array:
```ruby
[street_address, city, state, zip_code, bedrooms, bathrooms, square_feet]
```

# Upload a neighborhood

You can upload a neighborhood with an array of [houses that are well defined](#house-definition)

```
Rake::Task['upload_neighborhood'].execute(houses)
```