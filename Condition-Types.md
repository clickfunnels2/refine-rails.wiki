# Boolean
The boolean condition is for columns that are either true or false. In its basic form, it looks like this:

BooleanCondition.new("is_onboarded").with_display("Onboarded")
This condition has an `id` of `is_onboarded`, is applied against a column of `is_onboarded`, and has a display value to the end user of "Onboarded".

> Remember that condition IDs should be unique and should not change. If you want to disassociate the condition's ID from its attribute, you can explicitly call with_attribute('value') to set the attribute.

## Nullable Columns
If you have defined your boolean columns as nullable in your schema, the BooleanCondition can handle those nulls in a few different ways.

In the following example the `has_allergies` column was created as a nullable boolean. In contrast to the `is_onboarded` column, which is definitely going to always be true or false, the `has_allergies` column could reasonably be `null` if we don't yet know if an employee has any food allergies.

When it comes to `nullable` columns and the BooleanCondition, you have three options:

* Treat them as `nulls`.
* Treat them as `true`.
* Treat them as `false`.

## The Default
By default, the BooleanCondition treats `nulls` as actual `nulls`, but does not allow the user to choose them. We find this is the most conservative default configuration that avoids misrepresenting the data.

As an illustration, the following two conditions are exactly the same:
```
BooleanCondition.new('has_allergies')
 
BooleanCondition.new('has_allergies')
  .nulls_are_unknown
  .hide_unknowns
```
## Nulls as Unknown
If you decide that when the column is `null` the user should be able to filter down to just those records, you can turn on `show_unknowns`:
```
BooleanCondition.new('has_allergies')
  .show_unknowns
```
This will give the user an "Is Set" and "Is Not Set" clauses so that they can filter down to employees that have `has_allergies` set to `null`.

## Nulls as True of False
There are times where you want to treat a `null` value as either `true` or `false`.

If you wanted to assume that any employees that haven't filled out their allergy status aren't allergic to anything, you can do that by calling `nulls_are_false`.
```
# Nulls are treated as false, i.e.: they do not have allergies.
BooleanCondition::make('has_allergies')
  .nulls_are_false
```
On the other hand, if you're worried about accidentally causing an allergic reaction, you can treat all employees with unknown allergy statuses as allergic:
```
# Nulls are treated as true, i.e.: they have allergies.
BooleanCondition.new('has_allergies')
  .nulls_are_true
```
There's no "right" way to represent nulls, every app and every attribute are different. So choose whatever suits your needs the best!

## Clauses
* `CLAUSE_TRUE` - The attribute is `true`. Includes `null` if you have called `nulls_are_true`
* `CLAUSE_FALSE` - The attribute is `false`. Includes `null` if you have called `nulls_are_false`.
* `CLAUSE_SET` - The attribute is not null.
* `CLAUSE_NOT_SET` - The attribute is null.

# Date
See [Date Conditions](https://github.com/clickfunnels2/refine-rails/wiki/Date-Conditions)

# Date With Time
The DateWithTimeCondition is an extension of the [DateCondition](https://github.com/clickfunnels2/refine-rails/wiki/Date-Conditions), with the default attribute type set to "date with time".

Therefore, the following two conditions are equivalent:
```
# Using the Datetime condition.
DateWithTimeCondition.new('published_at');
 
# Using the Date condition, but setting the attribute to datetime.
DateCondition.new('published_at').attribute_is_date_with_time
```
To see what else is available to you, please read the [DateCondition](https://github.com/clickfunnels2/refine-rails/wiki/Date-Conditions)

# Numeric Condition

The numeric condition is used for filtering on numeric attributes. This can include both integers and floats.

## Basic Usage
```ruby
 NumericCondition.new('age')
```

This condition has an id of `age`, is applied against a column of `age`, and has a display value to the end user of "Age".

By default, the `NumericCondition` only allows integers through the validation process. If you would like to allow floats, you can call `allow_floats`:

```ruby
 NumericCondition.new('age').allow_floats
```

## Validation

The numeric condition uses Ruby's [`numericality](https://guides.rubyonrails.org/active_record_validations.html#numericality) validator under the hood. 

If you have not called `allow_floats`, then the Ruby [`only_integer`] rule is also applied.

## Clauses

Below you'll see all of the clauses available on the NumericCondition.

To read more general information about clauses, head over to the [clauses](ruby/conditions/clauses) page.

### `CLAUSE_EQUALS`
The attribute is equal to the user's input.

### `CLAUSE_DOESNT_EQUAL`
The attribute is not equal to the user's input.

### `CLAUSE_GREATER_THAN`
The attribute is greater than the user's input.

### `CLAUSE_GREATER_THAN_OR_EQUAL_TO`
The attribute is greater than or equal to the user's input.

### `CLAUSE_LESS_THAN`
The attribute is less than the user's input.

### `CLAUSE_LESS_THAN_OR_EQUAL_TO`
The attribute is less than or equal to the user's input.

### `CLAUSE_BETWEEN`
The attribute is between the two values that the user has entered.

### `CLAUSE_SET`
The attribute is not null.

### `CLAUSE_NOT_SET`
The attribute is null.

# Option Conditions
See [Option Conditions](https://github.com/clickfunnels2/refine-rails/wiki/Option-Condition) for details


# Text Condition

The TextCondition is for columns that hold strings. In its basic form it looks like this: 

```ruby
TextCondition.new('name')
```

This condition has an `id` of `name`, is applied against a column of `name`, and has a display value to the end user of "Name".

The TextCondition provides a number of clauses that let your users filter down to records that start with, end with, contain, or are exactly equal to what they're looking for. See below for more detail on each clause.

## Validation
The TextCondition will automatically validate that the user's input is present.

## Clauses

Below you'll see all of the clauses available on the TextCondition.

To read more general information about clauses, head over to the [clauses](/conditions/clauses) page.

### `CLAUSE_EQUALS`
The attribute exactly matches what the user has entered.

### `CLAUSE_DOESNT_EQUAL`
The attribute doesn't match what the user has entered, _or the attribute is null_.

The simplest way to represent "doesn't equal" in SQL would be `attribute != "value"`. This however will not return any records where `attribute` is `null`.

So if your attribute is a nullable column and your users are looking for "Employees where [title] [does not equal] [manager]", we have to add the `or title is null` to accurately represent what the user is looking for.

### `CLAUSE_STARTS_WITH`
The attribute starts with the value the user entered.

### `CLAUSE_DOESNT_START_WITH`
The attribute does not start with the value the user entered.

### `CLAUSE_ENDS_WITH`
The attribute ends with the value the user entered.

### `CLAUSE_DOESNT_END_WITH`
The attribute does not end with the value the user entered.

### `CLAUSE_CONTAINS`
The attribute contains the value the user entered.

### `CLAUSE_DOESNT_CONTAIN`
The attribute doesn't contain the value the user entered, _or is null_. (See `CLAUSE_DOESNT_EQUAL` for reasoning.)

### `CLAUSE_SET`
The attribute is not null and not an empty string (`''`).

### `CLAUSE_NOT_SET`
The attribute is null or is an empty string (`''`).


