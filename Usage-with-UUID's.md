**For Versions < 3.1.0**

When using ancestry with a uuid primary key column, it can happen that validation of a record fails due to the check of the primary key format.
The regex used for testing(against integers only) is in [ancestry.rb](https://github.com/stefankroes/ancestry/blob/master/lib/ancestry.rb):

```ruby
ANCESTRY_PATTERN = /\A[0-9]+(\/[0-9]+)*\Z/
```

It is used in the [sane_ancestry?](https://github.com/stefankroes/ancestry/blob/master/lib/ancestry/instance_methods.rb#L256), which is applied during the before_save callback via [:update_descendants_with_new_ancestry](https://github.com/stefankroes/ancestry/blob/master/lib/ancestry/has_ancestry.rb#L46)

Using rails you can simply override the above constant f.ex. in an initializer:

```ruby
module Ancestry
  # Setting the pattern this way silences the warning when
  # we overwrite a constant
  send :remove_const, :ANCESTRY_PATTERN
  const_set :ANCESTRY_PATTERN, /\A[\w\-]+(\/[\w\-]+)*\z/
end
```

Of course it depends on how your uuid's are shaped, this regex matches ids made up of: `a-zA-Z0-9_-`.

The Regex for [RFC 4122](https://www.ietf.org/rfc/rfc4122.txt) UUID is `/\A[0-9a-f]{8}-[0-9a-f]{4}-[1-5][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}/i` (matches versions 1 through 5, based on [this SO post](https://stackoverflow.com/questions/7905929/how-to-test-valid-uuid-guid/13653180#13653180)).

**Versions 3.1.0 and above**

Set the primary_key_format as `/\A[\w\-]+(\/[\w\-]+)*\z/` when calling `has_ancestry` method as mentioned [here](https://github.com/stefankroes/ancestry/blob/master/README.md#has_ancestry-options)

Example:

```ruby
class A < ApplicationRecord
  has_ancestry(primary_key_format: /\A[\w\-]+(\/[\w\-]+)*\z/)
end
```