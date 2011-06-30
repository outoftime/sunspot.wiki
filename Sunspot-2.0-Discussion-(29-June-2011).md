<pre>
20:04 &lt;@outoftime&gt; hello all!
20:04 &lt; alindeman&gt; Hi!
20:06 &lt;@outoftime&gt; so!
20:06 &lt; alindeman&gt; I haven't gotten anywhere yet :(
20:06 &lt; alindeman&gt; We're deploying a big thing at work tomorrow
20:07 &lt;@outoftime&gt; oh no worries
20:07 &lt;@outoftime&gt; until I actually produce something I'm certainly not going to fault others for the same : )
20:10 &lt;@outoftime&gt; OK so while we're waiting for nick (HEY nz) I guess I'll mention some of the things that I've been thinking about
20:11 &lt;@outoftime&gt; first, the lower level -- I'm pretty on board with making solrskates (formerly soolr) a pretty lightweight layer that doesn't try to expose the query as an object representation
20:11 &lt; alindeman&gt; Haha, love it
20:11 &lt;@outoftime&gt; but instead just expose methods to build boolean queries, embedded queries, and generally serialize literals correctly
20:12 &lt;@outoftime&gt; and then just expose a method_missing API that maps directly to Solr params
20:12 &lt;@outoftime&gt; so like
20:14 &lt;@outoftime&gt; Solrskates.q('delicious pizza').fq('category_id:5').facet(true, :limit =&gt; 10, :field =&gt; [:blog_id, :author_id])
20:14 &lt;@outoftime&gt; would return
20:14 &lt;@outoftime&gt; { :q =&gt; 'delicious pizza', :fq =&gt; 'category_id: 5', :facet =&gt; 'true', :"facet.limit" =&gt; 10, :"facet.field" =&gt; ['blog_id, 'author_id'] }
20:14 &lt; alindeman&gt; Sweet!
20:15 &lt;@outoftime&gt; when thinking about merging params, there are some things I'm not sure it would be smart at -- an example that's come to mind is dismax
20:15 &lt;@outoftime&gt; so if I have a bunch of dismax params that I want to merge with another bunch of dismax params, it might be too much to ask that it merges them into dismax subqueries in a single :q
20:16 &lt;@outoftime&gt; does that make sense? I'm thinking Sunspot can probably solve that problem simply by always using the embedded-query form of dismax
20:16 &lt;@outoftime&gt; but if say I had
20:16 &lt;@outoftime&gt; Solrskates.q('delicious pizza').q('extra pepperoni') it would know to concat them
20:16 &lt;@outoftime&gt; { :q =&gt; 'delicious pizza extra pepperoni' }
20:17 &lt;@outoftime&gt; whereas it would know to merge
20:17 &lt;@outoftime&gt; Solrskates.fq('category_id:5').fq('author_id:1') into { :fq =&gt; ['category_id: 5', 'author_id: 1'] }
20:17 &lt;@outoftime&gt; basically just setting up different merge rules for different param names/patterns
20:18 &lt;@outoftime&gt; does that seem reasonable?
20:19 &lt; alindeman&gt; Yep
20:19 &lt;@outoftime&gt; awesome
20:20 &lt;@outoftime&gt; ok so now for building queries
20:20 &lt;@outoftime&gt; Solrskates::Query(:category_id =&gt; 5)
20:20 &lt;@outoftime&gt; would return "category_id:5"
20:20 &lt;@outoftime&gt; Solrskates::Query(:published_at =&gt; { :less_than =&gt; Time.now })
20:21 &lt;@outoftime&gt; would return "published_at:(* TO 2011-06-29T20:18:00Z)"
20:21 &lt;@outoftime&gt; except properly escaped : )
20:21 &lt; alindeman&gt; Not sure how you feel about this, but mongo_mapper (or one of those other ones) allows stuff like :published_at.lt(Time.now)
20:21 &lt;@outoftime&gt; well sir
20:21 &lt;@outoftime&gt; I would be glad to tell you how I felt about that
20:21 &lt;@outoftime&gt; in no uncertain terms
20:21 &lt; alindeman&gt; Hahaha
20:22 &lt;@outoftime&gt; it's a horrible antipattern
20:22 &lt;@outoftime&gt; because it's defining methods on Symbol that are only used by MongoMapper
20:22 &lt;@outoftime&gt; and it means that any library that decides to do that clobbers any other library that decides to do that
20:23 &lt; alindeman&gt; True, and we wouldn't want to clobber mongo_mapper either
20:23 &lt;@outoftime&gt; exactly
20:23 &lt; alindeman&gt; Excellent, I like it
20:23 &lt;@outoftime&gt; I mean, I'd really like to use that nice library that extends AR for building complex conditions without string programming
20:23 &lt;@outoftime&gt; except I also use Mongoid and you can't use both for that exact reason
20:23 &lt;@outoftime&gt; so yeah. no overriding Symbol.
20:24 &lt;@outoftime&gt; but that doesn't mean I'm in love with what I proposed above. it's not especially pretty.
20:24 &lt;@outoftime&gt; so if you can think of anything better...
20:25 &lt; alindeman&gt; Not without more classes and such
20:25 &lt;@outoftime&gt; yeah
20:25 &lt;@outoftime&gt; my thoughts too
20:25 &lt;@outoftime&gt; I mean in Sunspot itself I'm thinking
20:26 &lt;@outoftime&gt; Post.search.where(:category_id =&gt; 1).lt(:published_at =&gt; Time.now) etc.
20:26 &lt;@outoftime&gt; which is the approach Mongoid takes with some scope types, but for the simpler ones it does the dirty symbol override
20:27 &lt;@outoftime&gt; OK how about connectives...
20:27 &lt; alindeman&gt; Yep, I think chaining is the way to go
20:28 &lt;@outoftime&gt; Solrskates::Query(:any_of =&gt; [{:category_id =&gt; 1}, { :author_id =&gt; 2}]) ?
20:28 &lt;@outoftime&gt; problem there is that :any_of goes where a field name would otherwise
20:29 &lt;@outoftime&gt; maybe Solrskates::Query needs some methods
20:29 &lt;@outoftime&gt; Solrskates::Query.where(:category_id =&gt; 1)
20:29 &lt;@outoftime&gt; Solrskates::Query.any_of({ :category_id =&gt; 1 }, { :author_id =&gt; 2 })
20:29 &lt;@outoftime&gt; Solrskates::Query.lt(:published_at =&gt; Time.now)
20:30 &lt;@outoftime&gt; so basically the same thing I proposed for Sunspot, except without the chaining at that levle
20:32 &lt;@outoftime&gt; huh but that still gets ugly when you're trying to nest...
20:32 &lt;@outoftime&gt; (published_at &lt; Time.now || evergreen == true)
20:32 &lt;@outoftime&gt; for instance
20:33 &lt; alindeman&gt; Right, I was trying to hink of how to phrase that
20:33 &lt;@outoftime&gt; Solrskates::Query(:any_of =&gt; [{ :published_at =&gt; { :less_than =&gt; Time.now }}, { :evergreen =&gt; true }])
20:35 &lt;@outoftime&gt; pretty hairy, but at least allows indefinite complexity through recursion...
20:35 &lt;@outoftime&gt; then the problem just becomes one of what if there is a field called 'any_of'
20:35 &lt;@outoftime&gt; one possible solution would be that symbols are connectives and strings are field names...?
20:36 &lt;@outoftime&gt; Solrskates::Query(:any_of =&gt; [{ 'published_at' =&gt; { :less_than =&gt; Time.now }}, { 'evergreen' =&gt; true }])
20:36 &lt;@outoftime&gt; anyone else in the room have thoughts on this, or curious about what the hell we're talking about?
20:39 &lt;@outoftime&gt; Solrskates::Query(:published_at =&gt; { :less_than =&gt; Time.now }).or(:evergreen =&gt; true)
20:40 &lt;@outoftime&gt; prettier but probably falls apart when nesting gets compl4ex
20:40 &lt; alindeman&gt; Yep, much easier to build one big hash I'd think
20:40 &lt;@outoftime&gt; what do you think of the symbol/string distinction?
20:40 &lt;@outoftime&gt; Rails has taught us not to think too much about that
20:40 &lt;@outoftime&gt; which I don't think is really a good thing
20:41 &lt; alindeman&gt; Part of me does this it's a bit dirty, but since it's a lower level library, I think it's OK
20:41 &lt; alindeman&gt; Er, think*
20:41 &lt;@outoftime&gt; or actually, how about -- you can always use symbols, but if you have a field name that is also a reserved key, just use a string to indicate it's a field name
20:41 &lt; alindeman&gt; But then Sunspot has to deal with that
20:42 &lt;@outoftime&gt; well Sunspot could just always pass field names as strings
20:42 &lt; alindeman&gt; Ahhh, true
20:42 &lt; alindeman&gt; I like that
20:42 &lt;@outoftime&gt; this seems like a not so bad solution.
20:42 &lt;@outoftime&gt; okay, awesome.
20:43 &lt;@outoftime&gt; so I think from the standpoint of setting up classes for indexing, what we've got is fantastic. just use the ::index method, do type inference with fallback to text and the ability to override
20:43 &lt;@outoftime&gt; agree?
20:44 &lt; squeegy&gt; outoftime: I'm reading / catching up, no questions yet, still digesting it all
20:44 &lt;@outoftime&gt; squeegy: cool
20:45 &lt;@outoftime&gt; squeegy: to give you some context, one of my goals with Sunspot 2 is to build it on top of a lower-level library that just makes building Solr queries easier without making any assumptions about your schema etc. My first crack at that was called Soolr and I constructed an entire Ruby object model to represent Solr queries
20:45 &lt; alindeman&gt; Will there be some sort of adapter that each knows how to do inference based on ActiveRecord, Mongoid, etc.. ?
20:45 &lt;@outoftime&gt; alindeman: absolutely
20:46 &lt;@outoftime&gt; alindeman: I'm expecting the adapters in SS2 to be *much* more robust
20:46 &lt; squeegy&gt; outoftime: yeah I've read the README and the soolr code you committed back in may
20:46 &lt;@outoftime&gt; squeegy: but I realized I was basically just re-typing the Solr query API in Ruby, without really adding a lot of value. so take 2 on that is "Solrskates", which just maintains the query as a params hash and only aims to do useful things -- build boolean queries, merge repeated params, serialize different types properly, etc.
20:47 &lt;@outoftime&gt; squeegy: Solrskates doesn't actually exist yet though : )
20:48 &lt; squeegy&gt; outoftime: sounds good
20:48 &lt;@outoftime&gt; squeegy: aws.
20:48 &lt;@outoftime&gt; so from the standpoint of Sunspot's query API, it seems like everyone would really like to go the chaining route, myself included
20:49 &lt; squeegy&gt; yeah, that works for me, I didn't like it in AR at first, but it has grown on me
20:49 &lt;@outoftime&gt; squeegy: yeah, me too -- I actually helped build a Sunspot-esque database query DSL for ActiveRecord 2 and was disappointed by the chaining in AR3
20:50 &lt;@outoftime&gt; squeegy: but it has its advantages, for sure.
20:50 &lt; squeegy&gt; outoftime: in my experience sunspot has done everything i could want it to do.  I'm mostly interested in understanding your thought process for designing the library.  Sunspot is by far one of the most robust and well designed libraries i have used
20:50 &lt;@outoftime&gt; squeegy: well that's really nice to hear!
20:50 &lt;@outoftime&gt; basically my big goal for Sunspot 2 is to make it drop-dead easy to use
20:51 &lt; squeegy&gt; definitely, although I've never had any issues
20:51 &lt; squeegy&gt; I've supported a few friends, but their biggest problem is the query syntax with blocks
20:51 &lt;@outoftime&gt; it's gotten a lot better, mostly thanks to the efforts of others. my initial releases of Sunspot::Rails were kind of a pain to set up
20:52 &lt;@outoftime&gt; squeegy: yeah, that's my big argument for switching to chaining. it will look familiar to people who have never seen Sunspot before.
20:52 &lt; squeegy&gt; yeah, most of their issues were understanding why something worked in irb and not in production
20:52 &lt;@outoftime&gt; heh, gotcha
20:52 &lt; squeegy&gt; once they pass the block an argument, and reference the methods that way, it all works :)
20:53 &lt; alindeman&gt; Also there are some edge cases where the block syntax creates some WTF moments .. like ivars
20:53 &lt;@outoftime&gt; totally
20:53 &lt;@outoftime&gt; so I think the new query-chaining DSL will make things a lot easier because of its familiarity
20:53 &lt;@outoftime&gt; and the new index setup DSL will make things a lot easier because it's less work -- let the adapter figure most everything out
20:54 &lt; squeegy&gt; you guys prefer the bare index syntax over a searchable block?
20:55 &lt;@outoftime&gt; another big goal is just making sure bootstrapping is painless -- one generator, good defaults, etc. we're largely there with Sunspot 1 but I think we can do better by starting with that in mind from the ground up
20:55 &lt; squeegy&gt; I definitely like the idea of the adapter inferring the types tho
20:55 &lt;@outoftime&gt; squeegy: yeah, mostly because the adapter should be able to figure out everything it needs to know through introspection. and if you don't need to manually specify types in most cases, there isn't much point in a block
20:55 &lt;@outoftime&gt; s/everything/much of
20:55 &lt; squeegy&gt; k, makes sense
20:56 &lt;@outoftime&gt; and again, runtime class configuration with a block isn't common in the Rails world -- it's not familiar
20:56 &lt; squeegy&gt; yeah, i assume you'll use the same technique as sunspot 1 and define solr_index and index if it is not already defined?
20:57 &lt;@outoftime&gt; squeegy: jury's out on that one : )
20:57 &lt;@outoftime&gt; squeegy: I think Sunspot 2 will have an explicit module include
20:57 &lt; squeegy&gt; I thought I remember someone mentioning that mongoid or mongomapper uses index as a class method already?
20:57 &lt;@outoftime&gt; squeegy: e.g. include Sunspot::Searchable
20:57 &lt;@outoftime&gt; squeegy: yes it does
20:57 &lt; tomcocca&gt; sorry i'm late, i was wondering if there was plans to support :referrences options on Polymorphic associations?
20:58 &lt; squeegy&gt; outoftime: I like the idea of being explicit with the include
20:58 &lt; squeegy&gt; outoftime: less "pollution" the better
20:58 &lt; tomcocca&gt; i know we had discussed this on the mailing list a long time ago
20:58 &lt;@outoftime&gt; so I'm wondering if maybe just providing a Sunspot::Searchable::NoConflict module for cases where the method names overlap would be best...
20:58 &lt;@outoftime&gt; tomcocca: my intention is to have :reference be a type, just like String or Integer
20:58 &lt; squeegy&gt; ah, now that's an interesting approach and makes sense
20:58 &lt; alindeman&gt; Might be too surprising for Mongoid users, though
20:59 &lt; alindeman&gt; Part of me now wants to reconsider the name .. make it solr_index :foo for everyone .. or similar?
20:59 &lt; tomcocca&gt; i like the idea of the whole: belongs_to :blog ; index :blog thing
20:59 &lt;@outoftime&gt; alindeman: and solr_search ?
20:59 &lt; tomcocca&gt; if that could also work with polymorphic it would be awesome
20:59 &lt;@outoftime&gt; tomcocca: yes, exactly. the adapter should be able to infer references just as it infers scalar types.
20:59 &lt; tomcocca&gt; awesome
21:00 &lt;@outoftime&gt; tomcocca: yeah, I don't think there's any need for reference fields to have a statically-defined class. just index each value with the class name and ID.
21:00 &lt; alindeman&gt; I suppose, yah .. it doesn't look as pretty .. but I think it is better than jumping through hoops when conflicts occur
21:00 &lt;@outoftime&gt; alindeman: there's certainly an argument for that. as I said, I think it's best we let that issue simmer and see if inspiration strikes
21:00 &lt; alindeman&gt; Sounds good
21:00 &lt; nz&gt; hello gentlemen!
21:01 &lt;@outoftime&gt; I certainly don't like the way SS1 does it. and I certainly don't like the idea of just clobbering other libraries' methods.
21:01 &lt;@outoftime&gt; nz: sir!
21:01 &lt;@outoftime&gt; nz: get yourself caught up : )
21:01 &lt; nz&gt; yeah no kidding
21:01 &lt; nz&gt; looks like some fun stuff going on in here
21:01 &lt; tomcocca&gt; are you going to be able to do the following:    index :name, :title, :location
21:01 &lt; squeegy&gt; outoftime: what do you think about including some of the test helper projects (or adaptions) in Sunspot 2?  Coming from the world of Rails I've grown accustomed to testing niceness being included.  Might be overkill, just a thought...
21:01 &lt;@outoftime&gt; tomcocca: I don't see why not
21:02 &lt; tomcocca&gt; or is each index going to need to be a specific definition
21:02 &lt;@outoftime&gt; tomcocca: well I assume that would be shorthand for index :name; index :title; index :location
21:02 &lt; tomcocca&gt; right exactly
21:02 &lt; squeegy&gt; outoftime: I'm specifically thinking about sunspot_matchers from pivotal labs (although i think it might be rspec specific)
21:02 &lt;@outoftime&gt; squeegy: I'm glad you mentioned that -- it is a big priority for me to have SS2 have really good support for testing
21:02 &lt;@outoftime&gt; tomcocca: yeah seems like an easy win
21:03 &lt;@outoftime&gt; squeegy: the core of that will be exposing introspection on Sunspot searches and setups
21:03 &lt;@outoftime&gt; squeegy: so like search.has_scope?(:category_id =&gt; 1)
21:03 &lt; tomcocca&gt; what about if you wanted each of those as a string (not fulltext) like so:    index :name, :title, :location, :as =&gt; :string
21:03 &lt; tomcocca&gt; asking too much ?
21:03 &lt;@outoftime&gt; squeegy: or Post.has_solr_field?(:title)
21:03 &lt; squeegy&gt; outoftime: awesome, that's exactly the type of introspection that would be helpful
21:04 &lt;@outoftime&gt; tomcocca: presumably any options you passed in would apply to all fields -- similarly to how AR3's validates() works
21:04 &lt; tomcocca&gt; yes! awesome
21:04 &lt; squeegy&gt; outoftime: I'm mostly interested in introspecting the search objects, but the models themselves could be useful
21:04 &lt;@outoftime&gt; squeegy: yep I'm sure that'd be the main use case, but might as well just do it across the board
21:05 &lt;@outoftime&gt; from a design standpoint, Sunspot 1 has a massive non-public API. I'd like to minimize the non-public API for Sunspot 2.
21:05 &lt; alindeman&gt; An easy way to mock out Sunspot would be nice
21:05 &lt; alindeman&gt; And then retrieve the last search
21:05 &lt;@outoftime&gt; alindeman: agreed.
21:06 &lt;@outoftime&gt; alindeman: probably a session proxy that ships with the library would do the job there
21:06 &lt; alindeman&gt; Yah! Cool
21:06 &lt; squeegy&gt; outoftime: makes sense to me, move those private methods into other classes
21:06 &lt;@outoftime&gt; (I happen to like the session proxy pattern a lot; I see that carrying over pretty much as-is to Sunspot 2)
21:06 &lt; squeegy&gt; yeah, session proxy is awesome
21:07 &lt; squeegy&gt; it was foreign to me at first, but I've grown to love the flexibility
21:07 &lt;@outoftime&gt; squeegy: well more than Sunspot 1 has entire classes that aren't considered part of the public API. it makes a lot of things confusing -- documentation, introspection, etc.
21:07 &lt; squeegy&gt; gotcha
21:07 &lt; alindeman&gt; Maybe some class level method to enable it .. (similar to how OmniAuth does it) .. Sunspot.test_mode = true or something
21:07 &lt;@outoftime&gt; alindeman: absolutely
21:07 &lt; alindeman&gt; Even if that actually just shuffles some session proxies around
21:07 &lt;@outoftime&gt; alindeman: absolutely!
21:08 &lt; alindeman&gt; Sweet
21:08 &lt;@outoftime&gt; like I should be able to call Post.solr_field(:title).type
21:08 &lt;@outoftime&gt; as part of the public API
21:08 &lt;@outoftime&gt; in SS1 you can do Sunspot::Setup.for(Post).type but none of that is part of the public API
21:09 &lt;@outoftime&gt; which is bologna (my bad)
21:10 &lt; nz&gt; IMO, Post.solr_fields # =&gt; [ #&lt;SolrField:0xdeadbeef&gt;, ... ]
21:11 &lt; nz&gt; or just a hash: Post.solr_fields # =&gt; { :title =&gt; { :type =&gt; :text, :proc =&gt; #&lt;Proc:...&gt; }, :content =&gt; { ... }}
21:11 &lt; nz&gt; and a #solr_hash method that can introspect on that configuration to build up the final Solr document
21:11 &lt; nz&gt; which #solr_index can send via RSolr over the wire
21:11 &lt;@outoftime&gt; nz: dig it
21:12 &lt;@outoftime&gt; nz: but also with a ::solr_field(name) convenience method
21:12 &lt; nz&gt; Or Post.solr_fields[name]...?
21:12 &lt;@outoftime&gt; nz: well yes that would be the implementation : )
21:12 &lt; nz&gt; I guess solr_field(name) maps easily enough to that :)
21:12 &lt; nz&gt; hah
21:13 &lt;@outoftime&gt; nz: have you had a chance to read over our Solrskates discussion?
21:13 &lt; nz&gt; yeah, bits
21:13 &lt; nz&gt; I have a crazy idea
21:13 &lt;@outoftime&gt; nz: oh snap
21:13 &lt; nz&gt; &gt; Solrskates::Query(:published_at =&gt; { :less_than =&gt; Time.now })
21:13 &lt; nz&gt; why not do some light compilation...?
21:13 &lt; nz&gt; and try to match AR's SQL-esque syntax
21:14 &lt; nz&gt; Post.search.where(['published_at &lt; ?', Time.now])
21:14 &lt; nz&gt; where we turn "foo &lt; bar" into "foo:[bar TO *]"
21:14 &lt;@outoftime&gt; nz: hmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmm
21:14 &lt; alindeman&gt; OTOH, AR is simply exposing SQL.  The underlying thing here is decidedly not SQL.
21:14 &lt;@outoftime&gt; yeah I'm not loving that idea
21:15 &lt;@outoftime&gt; I see the motivation
21:15 &lt; nz&gt; well, who says "less than" is SQL? I like to think it's a higher level concept :)
21:15 &lt;@outoftime&gt; but we're still kind of turning it into string programming
21:15 &lt;@outoftime&gt; i mean not really because of the substitutions
21:15 &lt;@outoftime&gt; but still
21:15 &lt; nz&gt; yes, slippery slope for sure
21:16 &lt; nz&gt; just injecting a crazy idea -- *I'm* certainly not excited enough about it to go and write it
21:16 &lt; nz&gt; yet ;)
21:16 &lt; nz&gt; something I *am* excited about...
21:16 &lt; nz&gt; a Sunspot 1.3 release
21:16 &lt;@outoftime&gt; oh good! because I'm not excited about that
21:16 &lt;@outoftime&gt; although in my new spirit of not procrastinating, I have been merging pull requests like a champ
21:17 &lt; nz&gt; how about lardawge on GitHub, eh?
21:17 &lt; nz&gt; that man deserves a medal
21:17 &lt;@outoftime&gt; yeah! Sunspot 1.3 Employee of the Month
21:17 &lt; nz&gt; Sunspot 1.3 VIP
21:17 &lt;@outoftime&gt; yes
21:17 &lt;@outoftime&gt; MVP?
21:17 &lt; nz&gt; MVP there you go
21:17 &lt;@outoftime&gt; it's settled, then.
21:18 &lt; alindeman&gt; Any thoughts on if we want/how to do syntax like "searchable :if =&gt; :foo?"
21:18 &lt; alindeman&gt; (aka https://github.com/outoftime/sunspot/pull/45 )
21:18 &lt; nz&gt; what was the consensus on the "index" method?
21:18 &lt; nz&gt; and its interference with mongoid? (mongomapper?)
21:18 &lt; squeegy&gt; I'm moving to my home office, be back in 10 if you all are still here
21:19 &lt; nz&gt; indexable :if =&gt; :foo
21:19 &lt; nz&gt; I like the idea
21:19 &lt; nz&gt; although there is some room for surprise
21:19 &lt; alindeman&gt; index conflicts was left to simmer
21:19 &lt;@outoftime&gt; right -- see if anything brilliant comes to mind
21:20 &lt;@outoftime&gt; if not, probably just have clunky namespaced methods -- solr_index, solr_search
21:20 &lt; nz&gt; with respect to syntax...
21:20 &lt; nz&gt; I'm sort of coming to the opinion that we should do a back-end overhaul that aims to be 100% syntax backwards compatible
21:20 &lt; nz&gt; as in, Sunspot's value is largely in its DSL
21:21 &lt; nz&gt; people love it. there are a lot of lines of code out there that use it
21:21 &lt; nz&gt; so what if Sunspot 2.0 is some hypothetical light DSL wrapper that implements some other lower-level cutting-edge awesome client?
21:21 &lt; nz&gt; that's a little bit what we're discussing, I think
21:22 &lt; nz&gt; since in any case I'm sure that a Sunspot 1.x syntax compatibility module is going to be necessary
21:23 &lt;@outoftime&gt; so wait
21:23 &lt;@outoftime&gt; hmm. this largely sounds like a semantic distinction
21:24 &lt; nz&gt; yes, definitely
21:24 &lt;@outoftime&gt; like either we build an awesome Solr library with all our new ideas and new API and call it solr_derby
21:24 &lt;@outoftime&gt; and then build a library called Sunspot that just implements the Sunspot 1.0 API on top of solr_derby
21:24 &lt;@outoftime&gt; or
21:24 &lt; nz&gt; yes, precisely
21:24 &lt;@outoftime&gt; we build an awesome Solr library with all our new ideas and new API and call it Sunspot 2.0
21:25 &lt; nz&gt; exactly right
21:25 &lt; nz&gt; what I'm thinking here...
21:25 &lt;@outoftime&gt; and then ship it with an optional module that exposes Sunspot 1.0's API
21:25 &lt; nz&gt; is RSpec 1.x vs 2.x
21:25 &lt;@outoftime&gt; go on
21:25 &lt; nz&gt; lots of backwards-incompatible changes
21:25 &lt;@outoftime&gt; were there?
21:25 &lt; nz&gt; yeah
21:25 &lt; nz&gt; well
21:25 &lt; alindeman&gt; I think new folks would respond a lot better to an API that looks like AR than Sunspot currently
21:25 &lt; nz&gt; in random stuff
21:26 &lt;@outoftime&gt; well regardless of the exact history of rspec
21:26 &lt;@outoftime&gt; go on
21:26 &lt; nz&gt; recently I was googling for some rspec information recently
21:26 &lt; nz&gt; and kept getting articles that used 1.x class names
21:26 &lt;@outoftime&gt; ah, yes.
21:26 &lt; nz&gt; that weren't compatible with 2.x
21:26 &lt; nz&gt; so we have this "Sunspot" namespace
21:27 &lt; nz&gt; and it has, for better or worse, come to represent largely the API in place now
21:27 &lt;@outoftime&gt; this is an intriguing line of thought.
21:27 &lt; nz&gt; so, this isn't a definitive argument yet for either approach
21:27 &lt; nz&gt; I could just as easily be talking about a compatibility module here
21:27 &lt;@outoftime&gt; i mean we need that at a minimum, no doubt
21:28 &lt; nz&gt; but I think it could make sense if we separate the concerns of "maintain the Sunspot DSL's conceptual consistency"
21:28 &lt;@outoftime&gt; more weight is lent to your idea, I would say, by the fact that all the big API changes were your ideas : )
21:28 &lt; nz&gt; with the concerns of "build a better Solr client"
21:28 &lt; nz&gt; haha
21:28 &lt; nz&gt; quite ;)
21:28 &lt; nz&gt; so it's like, "Sunspot user? Great, keep using it, you're done."
21:29 &lt; nz&gt; "Want to dig deeper? drop down to solr_derby under the hood."
21:29 &lt;@outoftime&gt; hmm
21:29 &lt;@outoftime&gt; so I guess that's what I'm having trouble being on board with
21:29 &lt;@outoftime&gt; I want our main product to be the new library with the sweet new API. I wouldn't want that to be "under the hood".
21:30 &lt;@outoftime&gt; I want a new version of Sunspot with a better, more intuitive API, but with the same basic premise.
21:30 &lt;@outoftime&gt; whether it's called Sunspot is not necessarily important
21:30 &lt; alindeman&gt; I feel like most folks won't have incredibly complicated search code, eh?  It certainly would be orders of magnitude simpler than most Rails 2 -&gt; 3 transitions, say.
21:30 &lt; alindeman&gt; And we get to standardize on a (IMHO) nicer overall syntax
21:31 &lt;@outoftime&gt; but this thing we've been designing, I want to be what people use by default going forward, unless they have existing Sunspot integrations they want to keep, or they just prefer the Sunspot 1.x DSL
21:31 &lt; nz&gt; alindeman: I think a lot of people stay on Rails 2 precisely because of the magnitude of that change :)
21:31 &lt; nz&gt; maybe I can simplify my main concern here...
21:31 &lt;@outoftime&gt; so if it's just a semantic distinction, continuing to tie the Sunspot brand to the current API, I'm totally open to that
21:31 &lt; nz&gt; if Sunspot 2.0 isn't a 100% backwards compatible upgrade, a lot of people won't upgrade
21:31 &lt;@outoftime&gt; understood
21:32 &lt;@outoftime&gt; but the day after we release whatever this thing is
21:32 &lt; nz&gt; and we'll be answering questions like "I'm still on Sunspot 1.2, and..." :)
21:32 &lt;@outoftime&gt; I want people to be installing our new thing and using our new API
21:32 &lt; nz&gt; cool
21:32 &lt; nz&gt; so I think we're converging on the idea of...
21:32 &lt;@outoftime&gt; not because they want to go "under the hood" -- because it's better
21:32 &lt; nz&gt; aggressively push forward
21:32 &lt; nz&gt; in an opinionated way
21:32 &lt; nz&gt; and make sure to support the old syntax
21:33 &lt;@outoftime&gt; yeah, I think from my standpoint that all needs to be invariant
21:33 &lt; nz&gt; cool
21:33 &lt; nz&gt; well, I can dig that for sure
21:33 &lt; nz&gt; oh, well, I guess before I move on...
21:34 &lt; nz&gt; maybe I should talk more about my SolrMapper concepts?
21:34 &lt;@outoftime&gt; by "opinionated" you mean opinionated about the schema, right?
21:34 &lt; nz&gt; I still would like to have a "ORM" of sorts that uses Solr as a persistence layer
21:34 &lt;@outoftime&gt; and i guess about how, for instance, fulltext searches should be performed (via dismax)
21:34 &lt; nz&gt; outoftime: yeah, opinionated in terms of schema, and DSL in the models
21:35 &lt; nz&gt; "you *should* be searching with Foo.search.where(:category =&gt; 'Bar').facet(:color)"
21:35 &lt;@outoftime&gt; I think I get it, but what's the alternative?
21:35 &lt;@outoftime&gt; exposing the Solr API directly with no translation?
21:35 &lt; nz&gt; no, also, opinionated in the sense of "this new API is better than the old one"
21:36 &lt;@outoftime&gt; gotcha.
21:36 &lt;@outoftime&gt; yes.
21:36 &lt; nz&gt; I was flirting with the idea of Sunspot purely maintaining its current DSL
21:36 &lt; nz&gt; and us forking the other fun stuff into some other lib
21:36 &lt;@outoftime&gt; although I wouldn't mind constructing the internals such that the DSL is easily swappable
21:36 &lt; nz&gt; well, we'll see what kind of burden that presents ;)
21:36 &lt;@outoftime&gt; (Sunspot 1 actually largely achieves that design goal, I think)
21:37 &lt;@outoftime&gt; (but I think a lot of what I had in mind for Sunspot 2 would, if anything, make that more difficult)
21:37 &lt; alindeman&gt; Remember as well that the more abstractions and historical knowledge required, the harder for new contributors to the code as well
21:37 &lt; nz&gt; with a general trend toward better introspection, I don't think that will be too bad...
21:37 &lt;@outoftime&gt; alindeman: good point
21:37 &lt; nz&gt; yeah, I think that's one of the few upsides of a rewrite
21:37 &lt; nz&gt; your history gets a lot shorter ;)
21:38 &lt;@outoftime&gt; sunspot needs it
21:38 &lt;@outoftime&gt; the internals were structured for a simpler library
21:38 &lt;@outoftime&gt; also I kind of wrote it not giving a shit about it being easy to use
21:38 &lt;@outoftime&gt; needs the rewrite
21:39 &lt; alindeman&gt; One of the other projects I contributed to: v1.x was terribly written, v2.x was an amazing piece of architecture, but few people could understand it fully, v3.x was well written but didn't take every abstraction to the max .. and the project is flourishing lots better
21:39 &lt;@outoftime&gt; I'd like to be shooting for v3.x then
21:39 &lt;@outoftime&gt; I'd like to think we skipped v1.x : )
21:40 &lt;@outoftime&gt; OK how about this
21:40 &lt; nz&gt; acts_as_solr was 1.x :)
21:40 &lt;@outoftime&gt; haha, fair enough
21:40 &lt; alindeman&gt; lol
21:41 &lt;@outoftime&gt; how about solrskates (because come on, that's an awesome name) becomes what we have envisioned as our next-generation Solr client. with some opinions, but also keeping its public API robust such that advanced users can make use of it without conforming to its opinions
21:41 &lt;@outoftime&gt; (ditching the idea of a standalone low-level library like Soolr)
21:42 &lt;@outoftime&gt; then Sunspot 2 becomes a fairly thin wrapper on top of Solrskates that just exposes Sunspot's API
21:42 &lt;@outoftime&gt; testing Sunspot 2 should be easy/DRY because we can just dogfood the Solrskates introspection capabilities
21:43 &lt; nz&gt; so... Option A! ;)
21:43 &lt; alindeman&gt; HAHA, yep
21:43 &lt; nz&gt; Solrskates is pretty sweet though
21:44 &lt; nz&gt; I'm seeing a chalk-on-pavement kind of aesthetic
21:44 &lt;@outoftime&gt; yeah nick I'm basically proposing what you proposed : )
21:44 &lt; nz&gt; with rollerstake wheels throwing off gnarly sparks!
21:44 &lt;@outoftime&gt; except ditching the standalone lower-level library
21:44 &lt;@outoftime&gt; because let's be honest, nobody wants to write that thing.
21:44 &lt;@outoftime&gt; or at least, the idea doesn't especially excite me.
21:44 &lt; nz&gt; yeah you seem pretty over soolr ;)
21:44 &lt;@outoftime&gt; oh I am way over soolr
21:44 &lt;@outoftime&gt; god, hours of my life wasted
21:45 &lt; nz&gt; not wasted!
21:45 &lt; nz&gt; exploring new concepts
21:45 &lt; squeegy&gt; why was it such a waste though?
21:45 &lt;@outoftime&gt; but even like my initial proposal for Solrskates, I'm kind of over
21:45 &lt;@outoftime&gt; squeegy: basically it ended up that I was documenting the Solr API by way of writing Ruby classes. it felt like writing Java.
21:46 &lt; nz&gt; I'm a big fan of hard-coding as little API knowledge as possible
21:46 &lt;@outoftime&gt; nz: yes I have very much come around to that idea
21:46 &lt; nz&gt; push that down to the docs. good docs are where it's at anyway
21:46 &lt;@outoftime&gt; nz: although I do think it's appropriate for a high-level abstraction like Sunspot itself.
21:47 &lt; nz&gt; yeah
21:47 &lt;@outoftime&gt; nz: at a certain point, it's better for a handful of us to learn the Solr API and all its quirks than for thousands of application programmers to have to do so.
21:47 &lt; nz&gt; yeah, true enough
21:47 &lt;@outoftime&gt; nz: would that be the case if we were writing against ElasticSearch? perhaps not.
21:47 &lt; squeegy&gt; outoftime: i was just going to say, i use sunspot and i know very little about solr
21:47 &lt; nz&gt; Sunspot = backwards compatible, no knowledge of Solr required? Solrskates = quick, light, and more flexible if you know Solr?
21:48 &lt;@outoftime&gt; nz: no : (
21:48 &lt; squeegy&gt; as our application has grown, i've had to learn more, but sunspot does a good job of keeping me dumb :)
21:48 &lt; nz&gt; outoftime: swing and a miss, then ;)
21:48 &lt; nz&gt; my what has become of me? I think of marketing before anything else these days ;)
21:48 &lt;@outoftime&gt; nz: what I've been trying to get across is that Solrskates should do the job that Sunspot does now.
21:49 &lt;@outoftime&gt; that's kind of a red line for me
21:49 &lt;@outoftime&gt; that we release something that does what sunspot does, but does it better. including with a sweet new API designed by a cool guy I know ; )
21:50 &lt; nz&gt; well if we're going to do searches like Post.search.fq(...).qf(...), that implies a certain level of knowledge about Solr right there
21:50 &lt; nz&gt; I think the requisite level of Solr knowledge we're assuming is a pretty legit conceptual point to make
21:50 &lt; squeegy&gt; at a certain point knowledge about boost (and other details) is hard to avoid
21:51 &lt;@outoftime&gt; nz: ok yes two different things are being confused
21:51 &lt; nz&gt; a benefit to less conceptual mapping, is that usage docs sort of double to explain Solr concepts
21:51 &lt; nz&gt; yeah, we're probably agreeing ;)
21:51 &lt;@outoftime&gt; first proposal for Solrskates: Solrskates.q('great pizza').fq('category_id:1')
21:52 &lt;@outoftime&gt; lightweight, transparently exposes the Solr API
21:52 &lt;@outoftime&gt; just makes life a bit easier
21:52 &lt;@outoftime&gt; second proposal for Solrskates: just a new name for Sunspot 2.0
21:52 &lt;@outoftime&gt; with Sunspot 2.0 being the name of the compatibility layer
21:53 &lt;@outoftime&gt; am I making sense? I realize it's incredibly confusing to use the same name for two entirely different ideas
21:54 &lt; nz&gt; maybe we let it simmer?
21:54 &lt;@outoftime&gt; damn, really?
21:54 &lt;@outoftime&gt; ok
21:54 &lt; nz&gt; I lean toward Solrskates lightly exposing/mapping the Solr API
21:54 &lt;@outoftime&gt; and how does the rest of the Sunspot universe look in that case?
21:54 &lt; nz&gt; which Sunspot 2.0 uses to map to the Sunspot DSL
21:55 &lt; nz&gt; with the same, lovable "searchable" and "search" blocks it's always had
21:55 &lt;@outoftime&gt; and what about the new API?
21:55 &lt; nz&gt; largely in Solrskates?
21:56 &lt; nz&gt; oh right
21:56 &lt; nz&gt; now I see where we've circled back
21:56 &lt;@outoftime&gt; yes : )
21:56 &lt;@outoftime&gt; basically we have three ideas but two names
21:56 &lt; nz&gt; I feel like we're trying to communicate in the wrong language!
21:56 &lt; nz&gt; haha
21:56 &lt;@outoftime&gt; hontou nee.
21:57 &lt;@outoftime&gt; so we've got
21:58 &lt;@outoftime&gt; 1) Lightweight wrapper with transparent API access
21:58 &lt;@outoftime&gt; 2) Library that does what Sunspot does better -- new non-transparent API, but better introspection, easier setup, etc.
21:58 &lt;@outoftime&gt; 3) The next version of Sunspot, which retains compatibility with the Sunspot 1.x API
21:59 &lt; nz&gt; yeah that sounds about right
22:00 &lt;@outoftime&gt; so from my standpoint, I wouldn't mind merging #1 and #2 into a single library, and just exposing lower-level functionality as part of the public API for those who want it.
22:00 &lt;@outoftime&gt; or at the very least, build #2 first, and then if it seems like one could cleanly extract #1, do it then
22:01 &lt;@outoftime&gt; but I could also be swayed to stay the course in building #1 first, and then building #2 on top of it from the outset
22:02 &lt; nz&gt; I personally favor starting with #1
22:03 &lt;@outoftime&gt; okay. I'm cool with that.
22:03 &lt; nz&gt; partly because I have other crazy ideas
22:03 &lt;@outoftime&gt; yes.
22:03 &lt; nz&gt; which represent a bit of a conceptual break
22:03 &lt;@outoftime&gt; yes.
22:03 &lt;@outoftime&gt; yes I would like to have #1 available for exactly that sort of thing
22:03 &lt;@outoftime&gt; okay, so I cut you off as we began to discuss SolrMapper, although I've glad we've got the above cleared up
22:04 &lt;@outoftime&gt; so can you dive into that again?
22:05 &lt; nz&gt; why certainly!
22:05 &lt; nz&gt; expect a gist momentarily
22:05 &lt; nz&gt; two of the things that I like here...
22:05 &lt; nz&gt; 1. Solr as a persistence layer
22:05 &lt; nz&gt; I have a lot of solr cores laying around, and I want to just throw data into them and get it back out again
22:06 &lt; nz&gt; from plain old Ruby scripts
22:06 &lt; nz&gt; also
22:06 &lt; nz&gt; I like opinionated schemas, but I am no stranger to tweaking them
22:06 &lt; nz&gt; I want my schema to define my DSL a little bit
22:07 &lt; nz&gt; ie. &lt;dynamicField name="*_text" .../&gt; gives me the "text" class method to define a text field
22:08 &lt; nz&gt; gist incoming
22:08 &lt;@outoftime&gt; okay
22:11 &lt;@outoftime&gt; gotta run in about 20 mins fyi : )
22:12 &lt; nz&gt; https://gist.github.com/1055137
22:13 &lt;@outoftime&gt; so it seems like SolrMapper would converge with #2 in the indexing structure
22:13 &lt;@outoftime&gt; but how much?
22:14 &lt;@outoftime&gt; most of the work in constructing the Solr document would still be up to #2, right?
22:14 &lt;@outoftime&gt; once you've got that, passing it to RSolr isn't really a big deal...
22:15 &lt; nz&gt; I just put in some updates, feel free to refresh there
22:16 &lt; nz&gt; gist-1 is about SolrMapper as a reasonably convenient and complete Solr client
22:16 &lt;@outoftime&gt; right
22:16 &lt; nz&gt; gist-2 points out that SolrMapper could be low-level enough to not care about anything. Just give it a reasonable hash that corresponds to your schema.xml
22:16 &lt;@outoftime&gt; as a persistence layer
22:16 &lt;@outoftime&gt; sure
22:16 &lt; nz&gt; that's the bit that could be reused, say, in a Sunspot 2.0 DSL mapper
22:17 &lt;@outoftime&gt; right, but again, once you've got that hash, how much value is SolrMapper adding?
22:17 &lt; nz&gt; instead of RSolr.add, use SolrMapper::Document.create
22:17 &lt; nz&gt; relative to the Solr API? or relative to our other ideas? ;)
22:17 &lt; nz&gt; I think there is a lot of overlap here with what we've been discussing
22:17 &lt;@outoftime&gt; what's the value add of SolrMapper::Document.create instead of RSolr.add
22:18 &lt; nz&gt; none
22:18 &lt;@outoftime&gt; sooooooo
22:18 &lt; nz&gt; I might not have named things suuuper well in the example
22:18 &lt; nz&gt; but my example Post.create...
22:18 &lt;@outoftime&gt; I mean, don't get me wrong, I think this is a great idea. I'm just not seeing the compelling argument for integrating it into Sunspot
22:19 &lt;@outoftime&gt; (or whatever #2 ends up being called)
22:19 &lt; nz&gt; introspects the class's field definitions, assembles that hash, sends it to Solr
22:19 &lt;@outoftime&gt; but a class that's searchable via Sunspot wouldn't inherit from SolrMapper::Document
22:19 &lt;@outoftime&gt; and thus SolrMapper wouldn't have field definitions for it
22:20 &lt;@outoftime&gt; unless...
22:21 &lt; nz&gt; unless maybe the searchable block was turned into a class that itself extends/includes SolrMapper::Document
22:21  * alindeman had to get back to work, will read backlog though
22:21 &lt; nz&gt; that's where the interesting potential for reuse happens
22:21 &lt;@outoftime&gt; if SolrMapper had something equivalent to the existing Sunspot::Setup
22:22 &lt;@outoftime&gt; so basically you could create a SolrMapper setup without actually instantiating a subclass of SolrMapper::Document
22:23 &lt;@outoftime&gt; then #2 would create a SolrMapper::Setup for each class being indexed
22:23 &lt; nz&gt; something like that
22:23 &lt;@outoftime&gt; with a bit of special behavior -- in particular, it would default to non-stored fields, whereas I assume SolrMapper itself would default to stored fields
22:24 &lt; nz&gt; right
22:24 &lt; nz&gt; tbh,
22:24 &lt; nz&gt; the part that I most care about
22:24 &lt;@outoftime&gt; then Sunspot proxies searches to SolrMapper, gets back a collection of SolrMapper::Documents just containing the IDs (and whatever other stored fields)
22:24 &lt; nz&gt; is being able to fire up a script, require a file, and then create classes like the ones in that gist-1 example :)
22:25 &lt;@outoftime&gt; and Sunspot (or #2) takes care of loading the model classes out of the main persistence layer
22:25 &lt; nz&gt; yes
22:25 &lt; nz&gt; exactl
22:25 &lt; nz&gt; y
22:25 &lt;@outoftime&gt; a compelling idea.
22:25 &lt;@outoftime&gt; I need to let that sink in -- I'm wondering if the overlap might not in fact be so great that it should be one library
22:26 &lt; nz&gt; so Sunspot is one way or another creating, then searching, a bunch of lightweight standalone Solr Documents
22:26 &lt;@outoftime&gt; (especially thinking from a documentation standpoint)
22:26 &lt;@outoftime&gt; right
22:26 &lt; nz&gt; which it then uses to do ActiveRecordy things
22:26 &lt;@outoftime&gt; right
22:26 &lt; nz&gt; hence my repeated return to the preference of forking the "fun" stuff into a new library
22:26 &lt; nz&gt; ;)
22:26 &lt;@outoftime&gt; nah
22:26 &lt;@outoftime&gt; let's put it all in #2
22:27 &lt; nz&gt; btw, this is already a WIP for search.rubygems.org
22:27 &lt; nz&gt; a light indexing DSL to describe a configuration
22:27 &lt; nz&gt; which indexing then uses to create a hash for RSolr
22:27 &lt; nz&gt; works well that way, since our only interface with rubygems.org proper will be webhooks
22:27 &lt; nz&gt; no access to its database
22:28 &lt;@outoftime&gt; really the diff between SolrMapper and what we have in mind for #2 is just exposing a public API for standalone documents
22:28 &lt;@outoftime&gt; adding standalone documents to #2 would not be a huge addition
22:28 &lt; nz&gt; yeah
22:28 &lt; nz&gt; I can see that
22:29 &lt;@outoftime&gt; right? then you get your wish, and we get to keep the meat of the code in one library, which keeps things simple from a documentation/contribution standpoint
22:30 &lt; nz&gt; yep!
22:30 &lt;@outoftime&gt; in fact, to be honest, I think you could probably do this with adapters.
22:31 &lt;@outoftime&gt; class Sunspot::StandaloneDocumentAdapter ; def load(doc) ; doc ; end ; end
22:31 &lt;@outoftime&gt; not saying that's necessarily the right approach, but just as a demonstration of how neatly the idea could fit into what Sunspot / #2 is already doing
22:31 &lt; nz&gt; sure
22:33 &lt;@outoftime&gt; so maybe give that some thought? I'm definitely coming around to the potential for overlap here, but I'd hate to have #2 be a separate library built on top of SolrMapper with all the meat in SolrMapper, again mostly from a documentation/contribution standpoint
22:35 &lt; nz&gt; I think I like where we've arrived on this point
22:35 &lt;@outoftime&gt; awesome. let's let it simmer to a rich golden brown
22:35 &lt;@outoftime&gt; and catch up soon with further inspiration
22:36 &lt; nz&gt; so you need to head out
22:36 &lt; nz&gt; but first
22:36 &lt;@outoftime&gt; yes
22:36 &lt; nz&gt; what's the status with running the integration tests? ;)
22:36 &lt; nz&gt; because that's not working for me lately
22:36 &lt;@outoftime&gt; oh um
22:36 &lt;@outoftime&gt; i mean i haven't tried to do that in months
22:36 &lt; nz&gt; I can run the sunspot specs, but not the integration specs
22:36 &lt;@outoftime&gt; soooooooooooooo your guess is probably considerably better than mine : )
22:36 &lt; nz&gt; hmm
22:36 &lt; nz&gt; bummer
22:37 &lt;@outoftime&gt; if an answer doesn't make itself available, shoot me an email tomorrow and I'll see what I can figure out
22:37 &lt; nz&gt; have you seen travisci?
22:37 &lt; nz&gt; https://github.com/travis-ci/travis-ci
22:37 &lt;@outoftime&gt; nope
22:37 &lt; nz&gt; http://travis-ci.org/
22:37 &lt; nz&gt; community CI tool
22:37 &lt; nz&gt; works great
22:37 &lt; nz&gt; we should use it
22:37 &lt;@outoftime&gt; that looks awesome
22:37 &lt;@outoftime&gt; i back it
22:38 &lt; nz&gt; we'd need to get our tests to a point of 'bundle install; bundle exec rake'
22:38 &lt;@outoftime&gt; we can probably make that happen
22:38 &lt; nz&gt; yeah
22:38 &lt;@outoftime&gt; assuming their servers have java
22:38 &lt;@outoftime&gt; i'm not sure java is packaged as a gem : )
22:38 &lt; nz&gt; or I can provide an index for the integration testing stuff
22:39 &lt;@outoftime&gt; ohhh
22:39 &lt;@outoftime&gt; not bad
22:39 &lt;@outoftime&gt; not bad at all.
22:39 &lt;@outoftime&gt; (although I'd still prefer to have it be self-contained if possible)
22:39 &lt; nz&gt; sure, less hassle to change versions and whatnot
22:40 &lt;@outoftime&gt; yep
22:40 &lt;@outoftime&gt; ok rly gotta go now!!
22:40 &lt;@outoftime&gt; talk to you soon
22:40 &lt; nz&gt; late!
</pre>