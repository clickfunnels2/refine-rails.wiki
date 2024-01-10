# Filters
The filter class is simply a class extending the `Refine::Filter` which provides all the business logic for your filter. You should have a Filter class defined for every core model you will want to provide filter behavior for. Best practice is to place all filters in the root app directory under `filters`. 

```
app/
├─ assets/
├─ controllers/
├─ filters/
│  └─ contacts_filter.rb
├─ helpers/
├─ models/
└─ views/
config/
db/
```
## Filter Generator
Refine provides a rails-like generator script for creating new filter classes which was demonstrated in the [installation instructions](https://github.com/clickfunnels2/refine-rails/wiki/Getting-Started#installation). This is meant as a scaffolding helper and should be updated with more complex conditions.
```
rails generate filter [lowercased model name] [attribute_name:condition_type] [attribute_name:condition_type] ...
```
In the installation instructions we used the example

```
rails generate filter contact name:text created_at:date id:numeric
```
`contact` is the lowercased model name so it corresponds with a model called `Contact`.

`name:text` is the contact's `name` attribute which we want to make a `TextCondition`

`created_at:date` is the contact's `created_at` attribute which we want to make a `DateCondition`

`id:numeric` is the contact's `id` attribute which we want to make a `NumericCondition`