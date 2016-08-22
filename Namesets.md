<< [[Blazer]]

**Trails and Links**

The trails of selections are saved in a text file in [JavaScript Object Notation (JSON)](json.org) format as shown in the example code monitor. It is called a nameset. Actually it is a collection of individual namesets, each, except the last ones, with a "Link" aspect connecting them up to form the trails.

**Switching**

Many namesets can be linked to the blazer's "Couplers" nameset, but only one can be "coupled" at one time. On selection of another coupler, the old coupler's nameset is _stringified_ and written to its originating text file. The new nameset is parsed as JavaScript objects for blazer display and manipulation.

**Unique addresses** 

New objects created by the links manager automatically receive a new number label, the largest integer of its nameset keys +1, made into a string for JSON. 

**Identifiers**

Each also receives three identifiers: Type, Context and Label. 

Type is basically for blazer/monitor direction. For example, links to a Grouping Type are used in generation of tabulated cells, documents, schedules, searches and such that have a commonality of type, rather than links to Assembly Type that combine to form definite entities that can be modelled and built. Groupings are useful for managing lists and navigation and Pivots offer simple reconfiguration for different tasks. 

Context may have many uses including search and crosslinking. 

Labels can be anything considered useful; the default for clones is the Context name plus sequential number.

**Classification**

Type, Context and Label identifiers combine to provide the classification for the word stores.

[[Word stores]] >>