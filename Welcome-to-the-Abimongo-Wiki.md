<html>
<body>
<!--StartFragment--><h1 data-start="399" data-end="433"><strong data-start="401" data-end="433">Welcome to the Abimongo Wiki</strong></h1>
<p data-start="435" data-end="708">Abimongo is a next-generation <strong data-start="465" data-end="484">MongoDB ORM/ODM</strong> designed for modern, scalable, multi-tenant applications.<br data-start="542" data-end="545">
This Wiki is your central hub for <strong data-start="579" data-end="654">guides, architecture notes, design decisions, and in-depth explanations</strong> that go beyond what the primary documentation covers.</p>
<p data-start="710" data-end="856">Whether you are a contributor, maintainer, or advanced user exploring the internals of Abimongo, this Wiki gives you the deeper insights you need.</p>
<hr data-start="858" data-end="861">
<h2 data-start="863" data-end="890"><strong data-start="866" data-end="890">What Is Abimongo?</strong></h2>
<p data-start="892" data-end="1054">Abimongo is a TypeScript-first data framework built to solve the challenges developers face when building <strong data-start="998" data-end="1053">multi-tenant, enterprise-grade MongoDB applications</strong>.</p>
<p data-start="1056" data-end="1068">It provides:</p>
<ul data-start="1070" data-end="1397">
<li data-start="1070" data-end="1114">
<p data-start="1072" data-end="1114">A clean and expressive <strong data-start="1095" data-end="1112">schema system</strong></p>
</li>
<li data-start="1115" data-end="1165">
<p data-start="1117" data-end="1165">Powerful <strong data-start="1126" data-end="1163">multi-tenant isolation mechanisms</strong></p>
</li>
<li data-start="1166" data-end="1220">
<p data-start="1168" data-end="1220">Built-in <strong data-start="1177" data-end="1205">Redis, RBAC, and GraphQL</strong> integrations</p>
</li>
<li data-start="1221" data-end="1286">
<p data-start="1223" data-end="1286">First-class support for <strong data-start="1247" data-end="1269">framework adapters</strong> (coming in v2)</p>
</li>
<li data-start="1287" data-end="1341">
<p data-start="1289" data-end="1341">A modern, pluggable <strong data-start="1309" data-end="1339">middleware &amp; hook pipeline</strong></p>
</li>
<li data-start="1342" data-end="1397">
<p data-start="1344" data-end="1397">CLI-powered project scaffolding for rapid development</p>
</li>
</ul>
<p data-start="1399" data-end="1543">Abimongo isn’t just a wrapper around MongoDB — it’s a complete data layer designed for <strong data-start="1486" data-end="1542">high-growth SaaS, platforms, and distributed systems</strong>.</p>
<hr data-start="1545" data-end="1548">
<h2 data-start="1550" data-end="1584"><strong data-start="1553" data-end="1584">Why Abimongo Was Created</strong></h2>
<p data-start="1586" data-end="1645">MongoDB is powerful but leaves many concerns to developers:</p>
<ul data-start="1647" data-end="2030">
<li data-start="1647" data-end="1685">
<p data-start="1649" data-end="1685">How do you properly isolate tenants?</p>
</li>
<li data-start="1686" data-end="1730">
<p data-start="1688" data-end="1730">How do you enforce RBAC at the data layer?</p>
</li>
<li data-start="1731" data-end="1792">
<p data-start="1733" data-end="1792">How do you unify models, schemas, hooks, and relationships?</p>
</li>
<li data-start="1793" data-end="1845">
<p data-start="1795" data-end="1845">How do you integrate MongoDB cleanly with GraphQL?</p>
</li>
<li data-start="1846" data-end="1903">
<p data-start="1848" data-end="1903">How do you structure large multi-service architectures?</p>
</li>
<li data-start="1904" data-end="1968">
<p data-start="1906" data-end="1968">How do you abstract caching (e.g., Redis) into the data model?</p>
</li>
<li data-start="1969" data-end="2030">
<p data-start="1971" data-end="2030">How do you avoid repeating boilerplate across applications?</p>
</li>
</ul>
<p data-start="2032" data-end="2225">Abimongo was built to answer these questions — and to bring a level of <strong data-start="2103" data-end="2144">structure, safety, and expressiveness</strong> to MongoDB development that traditionally required dozens of separate libraries.</p>
<hr data-start="2227" data-end="2230">
<h2 data-start="2232" data-end="2265"><strong data-start="2235" data-end="2265">High-Level Architecture</strong></h2>
<p data-start="2267" data-end="2298">Abimongo has four major layers:</p>
<ol data-start="2300" data-end="2874">
<li data-start="2300" data-end="2433">
<p data-start="2303" data-end="2433"><strong data-start="2303" data-end="2319">Core Runtime</strong><br data-start="2319" data-end="2322">
Handles connections, multi-tenancy, schema compilation, middleware engines, garbage collection, and caching.</p>
</li>
<li data-start="2435" data-end="2546">
<p data-start="2438" data-end="2546"><strong data-start="2438" data-end="2458">Models &amp; Schemas</strong><br data-start="2458" data-end="2461">
A declarative schema API that compiles directly into optimized MongoDB operations.</p>
</li>
<li data-start="2548" data-end="2677">
<p data-start="2551" data-end="2677"><strong data-start="2551" data-end="2569">Adapters (v2+)</strong><br data-start="2569" data-end="2572">
Allows Abimongo to plug into Express, Fastify, NestJS, Koa, hapi, GraphQL servers, or custom runtimes.</p>
</li>
<li data-start="2679" data-end="2874">
<p data-start="2682" data-end="2716"><strong data-start="2682" data-end="2697">CLI Tooling</strong><br data-start="2697" data-end="2700">
Commands for:</p>
<ul data-start="2720" data-end="2874">
<li data-start="2720" data-end="2744">
<p data-start="2722" data-end="2744">Scaffolding new apps</p>
</li>
<li data-start="2748" data-end="2768">
<p data-start="2750" data-end="2768">Generating types</p>
</li>
<li data-start="2772" data-end="2792">
<p data-start="2774" data-end="2792">Managing tenants</p>
</li>
<li data-start="2796" data-end="2829">
<p data-start="2798" data-end="2829">Bootstrapping GraphQL servers</p>
</li>
<li data-start="2833" data-end="2874">
<p data-start="2835" data-end="2874">Building ready-to-use project templates</p>
</li>
</ul>
</li>
</ol>
<p data-start="2876" data-end="2974">This layered approach gives Abimongo both <strong data-start="2918" data-end="2933">flexibility</strong> and <strong data-start="2938" data-end="2973">strong architectural guarantees</strong>.</p>
<hr data-start="2976" data-end="2979">
<h2 data-start="2981" data-end="3015"><strong data-start="2984" data-end="3015">Key Features at a Glance</strong></h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Feature | Description
-- | --
Multi-Tenancy | Built-in tenant isolation with middleware and dynamic context injection
GraphQL Integration | Auto-schema generation + resolvers powered directly by models
Redis Caching | Optional caching layer integrated directly into queries
RBAC | Granular role-based access controls at the model and field level
CLI Scaffolding | Create entire applications using Abimongo in minutes
Middleware / Hooks | Pre/post hooks for create, update, delete, query operations
Tenant-Aware Garbage Collector | Efficient background cleanup
Framework Adapters (v2) | Express, Fastify, NestJS, Koa, hapi, GraphQL, and more

</div></div>
<hr data-start="3744" data-end="3747">
<h2 data-start="3749" data-end="3780"><strong data-start="3752" data-end="3780">What This Wiki Covers</strong></h2>
<p data-start="3782" data-end="3948">The official documentation covers usage, API references, guides, and examples.<br data-start="3860" data-end="3863">
This Wiki is focused on the <strong data-start="3891" data-end="3936">"behind the scenes" engineering narrative</strong>, including:</p>
<h3 data-start="3950" data-end="3991">✔️ Architecture &amp; Design Philosophy</h3>
<p data-start="3992" data-end="4075">Why certain patterns were chosen and how they solve long-term scalability problems.</p>
<h3 data-start="4077" data-end="4114">✔️ Deep Dive Into Multi-Tenancy</h3>
<p data-start="4115" data-end="4196">Internal workings of tenant resolution, context propagation, and request mapping.</p>
<h3 data-start="4198" data-end="4226">✔️ Adapter Design (v2)</h3>
<p data-start="4227" data-end="4296">How adapters work, the motivations, and how to build custom adapters.</p>
<h3 data-start="4298" data-end="4342">✔️ Internal Modules &amp; Responsibilities</h3>
<p data-start="4343" data-end="4415">Connection manager, hook engine, schema compiler, cache interfaces, etc.</p>
<h3 data-start="4417" data-end="4448">✔️ Contribution Standards</h3>
<p data-start="4449" data-end="4520">How to contribute new features, adapters, packages, or ecosystem tools.</p>
<h3 data-start="4522" data-end="4550">✔️ Roadmap &amp; Direction</h3>
<p data-start="4551" data-end="4596">Where Abimongo is heading in future releases.</p>
<hr data-start="4598" data-end="4601">
<h2 data-start="4603" data-end="4630"><strong data-start="4606" data-end="4630">How to Contribute</strong></h2>
<p data-start="4632" data-end="4670">We welcome contributions of all forms:</p>
<ul data-start="4672" data-end="4806">
<li data-start="4672" data-end="4689">
<p data-start="4674" data-end="4689">Pull requests</p>
</li>
<li data-start="4690" data-end="4706">
<p data-start="4692" data-end="4706">New adapters</p>
</li>
<li data-start="4707" data-end="4720">
<p data-start="4709" data-end="4720">Bug fixes</p>
</li>
<li data-start="4721" data-end="4742">
<p data-start="4723" data-end="4742">Feature proposals</p>
</li>
<li data-start="4743" data-end="4773">
<p data-start="4745" data-end="4773">Documentation improvements</p>
</li>
<li data-start="4774" data-end="4806">
<p data-start="4776" data-end="4806">Benchmarks &amp; performance tools</p>
</li>
</ul>
<p data-start="4808" data-end="4883">Start by reading the <strong data-start="4829" data-end="4851">Contributing Guide</strong> and open a discussion or issue.</p>
<p data-start="4885" data-end="4937">GitHub repo:<br data-start="4897" data-end="4900">
🔗 <a data-start="4903" data-end="4937" rel="noopener" target="_new" class="decorated-link" href="https://github.com/NodEm9/abimongo">https://github.com/NodEm9/abimongo<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
<hr data-start="4939" data-end="4942">
<h2 data-start="4944" data-end="4963"><strong data-start="4947" data-end="4963">Final Note</strong></h2>
<p data-start="4965" data-end="5159">Abimongo is built for developers who are pushing the limits of what modern MongoDB applications can be.<br data-start="5068" data-end="5071">
This Wiki exists to share the ideas, reasoning, and engineering that went into its core.</p>
<p data-start="5161" data-end="5215">Welcome — and thank you for being part of the journey.</p>
<!--EndFragment-->
</body>
</html>
