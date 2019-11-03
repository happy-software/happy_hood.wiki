You can upload a neighborhood with the following information:

# Upload a neighborhood

You can upload a neighborhood with an array of [houses that are well defined](#house-definition)

\* required

- `neighborhood_name`*
- `zip_code`*
- `houses`*

```
Rake::Task['upload_neighborhood'].execute({neighborhood_name: neighborhood_name, neighborhood_zip_code: neighborhood_zip_code, neighborhood_data: houses})
```


# House Definition

\* required

- Address* (split into: `street_address`, `zip_code`, `city`, & `state`)
- Bedroom Count(`bedrooms`)
- Bathroom Count (`bathrooms`)
- Square feet (`square_feet`)

You can represent a house as an array:
```ruby
[street_address, city, state, zip_code, bedrooms, bathrooms, square_feet]

Ex.
["407 Solar Way", "Tampa",'FL', "33635", 3, 2.5, 1420.50]
```
