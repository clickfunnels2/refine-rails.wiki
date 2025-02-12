# Filter Inspector
Starting with version 2.13.4 - Refine now includes helper methods you can call on a filter before it has run `get_query` to check for certain questions you might have about that filter's complexity. What this does is look at the blueprint on the filter and responds with true/false values to answer questions you might have.
This could be useful for:

1. Protecting users from constructing filters that will return unexpected results or be non-performant
2. Short-curcuit refine in certain situations to better control the query generated.
3. Track how often users are using specific conditions

## Methods
Below are the methods available today and what they do

### Uses Or?
Returns true if the blueprint is using an OR conjunction anywhere

Usage: 

```
filter.uses_or?
```

### Uses And?
Returns true if the blueprint is using an AND conjunction anywhere

Usage:

```
filter.uses_and?
```

### Uses Condition
```uses_condition(condition_id, using_clauses: [])```
Returns true if the blueprint is using the specified condition. Optionally you may add `using_clauses` to ascertain if certain clauses are being used with that condition.

Usage: 

```
filter.uses_condition("first_name")
```

Usage with clauses

```
filter.uses_condition("tags.id", using_clauses: [Refine::Conditions::Clauses::DOESNT_CONTAIN, Refine::Conditions::Clauses::DOESNT_EQUAL])
```

### Uses Condition At Least
```uses_condition_at_least(condition_id, occurrences: 1)```
Returns true if the blueprint is using the specified condition at least `occurrences` times. If `occurrences` is not supplied it behaves like the simplistic form of `uses_condition`

Usage: 

```
filter.uses_condition_at_least("tags.id", occurrences: 2)
```

### Uses Negative Clause?
Returns true if the blueprint has any negative clauses amongst any conditions. Refine defines a negative clause as one of 
```
negative_clauses = [
        Refine::Conditions::Clauses::NOT_IN,
        Refine::Conditions::Clauses::NOT_SET,
        Refine::Conditions::Clauses::DOESNT_EQUAL,
        Refine::Conditions::Clauses::DOESNT_CONTAIN
      ]
```

Usage:

```
filter.uses_negative_clause?
```