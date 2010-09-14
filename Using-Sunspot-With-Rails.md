For Rails 3:
In bundler add the following line (no longer need lib or require):
gem "sunspot_rails", ">= 1.2.rc3"

In your terminal run:
bundle install
rails generate sunspot_rails:install
rake sunspot:solr:start
rake sunspot:reindex

