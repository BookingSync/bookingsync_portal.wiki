In order to add source_id to `Account` and assign it when app is being installed:

 11. Update your `Gemfile`:



```
gem 'bookingsync_portal', '>= 0.3.4'

```

2. Install new migration `rake bookingsync_portal:install:migrations` - this should copy `20160112122758_add_synced_source_id_to_account.rb` to your app and run `rake db:migrate`.

3. Add `config.source_name = 'ExampleApp'` to `config/initializers/bookingsync_portal.rb` file. This will be used as your application source name.

For already existing accounts run the following code that will update their source_id
```
Account.all.each { |account| BookingsyncPortal::Write::EnsureSourceExists.new(account).call }
```