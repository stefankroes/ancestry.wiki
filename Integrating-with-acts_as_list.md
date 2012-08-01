If you want [acts_as_list](https://github.com/swanandp/acts_as_list) to work with ancestry, getting the sorting "sorted out" can be tricky.

The correct solution is [hidden in one closed issue](https://github.com/stefankroes/ancestry/issues/78), but it's not trivial; here it is:

```ruby
class Page < ActiveRecord::Base
  has_ancestry
  acts_as_list

  def scope_condition
    ancestry ? "ancestry = '#{ancestry}'" : 'ancestry IS NULL'
  end
end
```

Explanation: `acts_as_list` has a `:scope` option, but it can't be used on this case, since some logic is needed (roots are different from the rest of nodes, since their ancestry string is nil, not the empty string). Instead of using the `:scope` option, one can use the slightly more cumbersome `scope_condition` method, on which logic can be used.