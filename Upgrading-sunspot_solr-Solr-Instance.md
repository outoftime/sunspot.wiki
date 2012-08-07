This is kind of a hack, but it for your development env only, so it's Ok ;)

So we are going to upgrade the Solr instance that comes pre-installed with the sunspot_solr gem. Currently its version is 1.3 and I successfully upgrade it up to the 3.5 version. This is a step-by-step about how to doing it:

* Stop all (in all your envs) your Solr instances with the rake task "bundle exec rake sunspot:solr:stop"
* Download the lastest Solr version (or my working one) from here http://apache.rediris.es/lucene/solr/ and unzip it
* Locate where is installed your sunspot_solr gem. To do it run: "bundle show sunspot_solr"
* Move to this dir (cd to it) and rename the 'solr' folder to 'solr-original'
* Copy the examples folder from the Solr distribution you have downloaded into the gem folder "cp -r solr_path/example **.**"
* Rename the 'example' folder 'solr'.  "mv example solr" 

That's it, you have upgraded your Solr instance. You can start it: "bundle exec rake sunspot:solr:start" and reindex ""bundle exec rake sunspot:solr:reindex". Go to [http://localhost:8982/solr/admin/registry.jsp](http://localhost:8982/solr/admin/registry.jsp) and verify the version number.
