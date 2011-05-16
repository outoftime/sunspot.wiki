# Sunspot 2.0 #

The purpose of this document is to provide a framework for the development of Sunspot 2.0 using the README-driven development model. Sunspot 2.0 does not yet exist, but this document aims to describe the functionality that we hope to achieve when we build it.

## Installation ##

#### Rails 3 ####

Just add Sunspot to your `Gemfile`:

    gem 'sunspot'

#### Rails 2 ####

Install the gem:

    $ sudo gem install sunspot

Then add the dependency to your `environment.rb`:

    config.gem 'sunspot'

_**Note**: The `sunspot-rails` gem no longer needs to be installed. As of version 2.0, Sunspot will automatically include Rails integration if you load it in a Rails environment; it still works fine in a non-Rails environment as well._

## Configuration and running ##

Sunspot can be run without any explicit configuration, but if you're using Rails, the easiest way to maintain a consistent configuration across your team is to use the built-in generator to add configurations to your project:

    $ script/rails generate sunspot

This will create the following new files in the current directory:

    config/sunspot.yml
    solr/conf/schema.xml
    solr/conf/solrconfig.xml
    solr/data/.gitignore

The `sunspot.yml` file is used for application-level configuration of Sunspot. This includes a URL at which Sunspot can access Solr; if the hostname of this URL is `localhost` or `127.0.0.1`, the `sunspot-solr` executable will also use the configuration you've specified to start up the bundled Solr instance. An example `sunspot.yml` might look like this:

    production:
      solr: http://solr.my-host.com/solr
    development:
      solr:
        url: http://localhost:8982/solr
        max_memory: 1024M
        # TK more configuration options here

The files in the `solr/conf` directory are used directly by the bundled Solr instance when you run it locally. You probably won't need to change it, but if you need advanced customization of Solr's behavior, these files are where you can do that. The `solr/data` directory contains your actual Solr index on disk, and is thus excluded from Git for you.

To start Solr in your development environment, simply run:

    $ sunspot-solr start

If you run this from the root of a Rails project, Sunspot will detect that and use your `config/sunspot.yml` if it's present.

## Setting up your classes for search ##

Sunspot is designed to index and search Ruby objects that are persisted to a separate primary data store. Sunspot supports ActiveRecord, DataMapper, Mongoid, and MongoMapper [**TK what else?**] out of the box; it's quite easy to add support for other persistence layers. See the documentation for Sunspot::Adapter.

Configuring a model class for search primarily consists of defining which fields Sunspot should index, and setting those fields up with various options. **Fields do not need to correspond to database columns**; Sunspot will happily any index the return value of any method your object responds to.