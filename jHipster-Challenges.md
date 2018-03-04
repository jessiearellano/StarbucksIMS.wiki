jHipster has basic code generation capabilities, but it's not superb. Some of the code is kind of ganky. We're going to try to use the good parts and hand-code around the bad parts.

# Overview

jHipster is going to make this application rock. But it's not all roses. 

Some of the good parts:
* Creating a table and browser set for both the backend and frontend in a jHipster app is about 20 new files. On the upside, the patterns are the same for each new table, so the files are easily recognizable once one understands how a single table is created.
* There's a lot of detail in the generated files that would take a long time to generate by hand. 

Some of the bad parts:
* There's not a lot of control over how the database gets generated. Our data model is pretty simple, but jHipster isn't really able (as I can see) to generate from JDL once we start linking tables with primary keys that are existing SKUs, store IDs and employee IDs. 
* From previous experience, if the tools show weakness early on, it's best not to depend on them later.

This isn't a knock on jHipster, btw, it expects that specialized problems will be built by hand. But it can do some things better than the skills that you guys are approaching the problem with, so let's let it do what it can and not get bogged down with risk in potential limitations.

# Plan

1. Tables that can stand alone can be generated with the JDL generator and left alone. By "stand alone", I mean they don't have any display links. An example of this would be a table such as the SKU table. Stores have inventory that depends on the SKU table, but the SKU doesn't depend on the stores. 
1. Tables that have other links probably can be generated to start with, but then hand-modified. The Store table is a good example here. Once the store is generated, we need to give it some inventory. But that inventory browser is not something jHipster can do straight from JDL generation. So generate the basic store, then hand modify the results. The generation should take a few hours, but the modification could be very time consuming and we should plan it will take much more time.

I would plan to not start any new features or tables after half of the remaining time is elapsed. Leave yourself ample time for debugging. This is going to be a hard project and you can always add more features later.