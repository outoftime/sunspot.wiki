## Configuring Solr in Production

Recommended Guideline for configuring Solr with a Tomcat server: [[http://wiki.apache.org/solr/SolrTomcat]]

## OS Specific Setup Guides

* [[Ubuntu 10.04 LTS Server]]
* [[Configure Solr on Ubuntu, the quickest way]]
* [Ubuntu/Jetty](http://kingstonlabs.blogspot.com/2012/06/installing-solr-36-on-ubuntu-1204.html)

## Chef Recipes

 - For installing Solr with Jetty on Ubuntu use these:
   - [java](http://cookbooks.opscode.com/cookbooks/java)
   - [jetty](http://github.com/theozaurus/chef-jetty)
   - [solr](http://github.com/theozaurus/chef-solr)
 - For installing Solr with Tomcat (supporting multi core config) on Ubuntu see:
   - [tomcat-solr](https://github.com/joost/tomcat-solr) as a starting point

## sunspot.yml
<pre><code>production:
  solr:
    hostname: solrserver
    port: 8080 #tomcat defaults to port 8080
    path: '/solr-example'
    log_level: WARNING
    pid_dir: '/var/run'

development:
  solr:
    hostname: localhost
    port: 8982
    log_level: INFO
    # pid_dir: defaults to 'app/solr/pids/development'
    # bind_address: defaults to '0.0.0.0' which binds to every interface
  disabled: false # note that this is not indented within `solr`

test:
  solr:
    hostname: localhost
    port: 8981
    log_level: WARNING

</code></pre>

## Rake Tasks Respond to Environment

Notice that the above configuration details that the server run on a different port for each environment.  Provide the rake tasks with the correct rails environment on start/stop/run.  E.g.:
<pre><code>
RAILS_ENV=test rake sunspot:solr:start
</code></pre>

## Testing with Rails

You may want to look at the [sunspot-rails-tester gem](https://github.com/justinko/sunspot-rails-tester)