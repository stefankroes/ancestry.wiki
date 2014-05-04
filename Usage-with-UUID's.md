When using ancestry with a uuid primary key column, it can happen that validation of a record fails due to the check of the primary key format.
The regex used for testing(against integers only) is in [ancestry.rb](https://github.com/stefankroes/ancestry/blob/master/lib/ancestry.rb):

    ANCESTRY_PATTERN = /\A[0-9]+(\/[0-9]+)*\Z/

It is used in the [sane_ancestry?](https://github.com/stefankroes/ancestry/blob/master/lib/ancestry/instance_methods.rb#L256), which is applied during the before_save callback via [:update_descendants_with_new_ancestry](https://github.com/stefankroes/ancestry/blob/master/lib/ancestry/has_ancestry.rb#L46)

Using rails you can simply override the above constant f.ex. in an initializer:

    module Ancestry
      # Setting the pattern this way silences the warning when
      # we overwrite a constant
      send :remove_const, :ANCESTRY_PATTERN
      const_set :ANCESTRY_PATTERN, /\A[\w\-]+(\/[\w\-]+)*\z/
    end

Of course it depends on how your uuid's are shaped, this regex matches ids made up of: `a-zA-Z0-9_-`