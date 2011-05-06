## Configuring Solr in Production

Recommended Guideline for configuring Solr with a Tomcat server: [[http://wiki.apache.org/solr/SolrTomcat]]

## OS Specific Setup Guides

* [[Ubuntu 10.04 LTS Server]]
* [[Configure Solr on Ubuntu, the quickest way]]

## Chef Recipes

 - For installing Solr with Jetty on Ubuntu use these:
   - [java](http://cookbooks.opscode.com/cookbooks/java)
   - [jetty](http://github.com/theozaurus/chef-jetty)
   - [solr](http://github.com/theozaurus/chef-solr)

## sunspot.yml
<pre><code>production:
  solr:
    hostname: solrserver
    port: 8080 #tomcat defaults to port 8080
    path: '/solr-example'
    log_level: WARNING

development:
  solr:
    hostname: localhost
    port: 8982
    log_level: INFO

test:
  solr:
    hostname: localhost
    port: 8981
    log_level: WARNING
</code></pre>