Welcome to the initial commit of **proj**.  

This has been an off-and-on labor of mine for over 12 years, starting with a need to process 100's of GB of XML data--over and over again until my eyeballs popped--looking for "signal data" upon which I can come up with ideas to write a thesis (and "perish" otherwise, of course).  

Throughout the years, the name changed from parse.exe to xml2csv.exe to proj today.  It takes XML, JSON, log files (of the log4j variety), and CSV files as input, and outputs CSVs.

**proj** takes hierarchical data contained in the input files and "projects" the data onto a flat CSV files for immediate reading on the command line, or as a source to another analytics tool.

Using other people's tools usually entails: 
1.) hearing the author wax and gloat and look for validation
2.) dealing with broken behavior
3.) learning and adopting someone else's mental model of working with data
4.) bad documentation, perhaps being either too sparse or too convoluted

I will do my upmost to not wax and gloat and look for validation.  The real purpose of this document is to be an effort an *a* tool to deal with the possibility that someone else might use it, along with the side benefit of educating potential clients of employers of what I do.

I had happily open-sourced this code a few years ago to mitigate a legal concern with a company but I withheld actually making it open (i.e. put it on github) until now precisely because of the issues 2 through 4.  Like anyone else, I love to see people become more productive as a result of my own efforts, but getting from point A to point B requires a lot of groundwork.  I am not sure how far I will get.

Meanwhile, I respect your time, and I respect your mental map of your software world and how you want to work with data.

History/motivation/scope/etc:

Working with data is cluttered with tools.  Why should I add to that clutter?  My best answer, for proj, is that it is aims to the least cognitively frictional. There are excellent libraries out there for the processing of text data, and there are a lot of people who would enjoy coding against these libraries. I ripped out the API-ish stuff out of it, though, and am now maintaining the tool for command-line use only, out of the theme of providing adhoc queries on text files "without leaving the command line."

XML and JSON are semi-structured.  They are also relational, given the various 1:M relationships are represented with them.  When I wrote "xmlparse.exe" I found myself creating tons of relationships merely by adding-on and wrapping existing results with more inputs and output information. To facilitate my work pattern of "run a bunch of code now, ask questions later" I generated lots and lots of data with only about 5% of it actually important for any ad hoc query I would make *after* the computationally expensive activity of gathering the data.

I wanted the tool to simply produce columns that related things, and do some statistics. At the time there wasn't anything out there that worked on very large sets of text data, so I began my own effort in C++ and ate my own dogfood as I shaped the tool into something that anyone could use.

A query scenario would look might go something like this: I have a folder full of XML data with whatever deep structure containing known XML element names `p`, `time` and `score`.  I am not sure what to ask of the data, but lets start with: "as a function of experiment parameter `p`, what is the average time it took to run, and the score?

```
cat *.xml | proj p avg(time) avg(score)
p,avg(time),avg(score)
0.0,3.3,102.14
0.5,20.3,779.19
1.0,67.3,610.33
... and so on
```

(I nixed attempts to pretty print the output... that can be done with downstream formatters of the users' liking.)

This gives me immediate information.  I decide that this table isn't telling the whole story, and perhaps I'm missing an important dimension, so I *up-arrow* to edit the previous command to add another dimension:

```
cat *.xml | proj p q avg(time) avg(score)
p,q,avg(time),avg(score)
0.0,1,0.3,56.14
0.0,2,5.2,104.11
0.0,3,5.9,123.87
0.5,1,20.3,69.19
0.5,2,98.3,334.19
0.5,3,441.4,1003.8
1.0,1,67.3,610.33
... and so on
```

So what's the most economical choice of `p` and `q`?  Maybe taking the ratio of the average time and average score?  Maybe take a correlation between `p` and those measures?  These are the kinds of things I wanted to do without the hassle of using a separate analytic tool (Excel hell) that distracts me from the questions I just wanted answers to now.

Before I wrap this up, I want to answer two basic question that might have occurred to you: why are you getting away with just specifying p?  Could it be ambiguous?  Are you subject to issues with the relative nesting of `p` and `q`?  

Yes, and yes.  

To the first question: `p` is shorthand for `*.p` which means "any occurrence of `p` at any depth."  We can be more restrictive: e.g. `params.p` refers to the XML element "p" that is a child of the XML element "params". I call these *paths*.  **proj** internally pattern-matches the structure of the input stream against these path specifications.  

The intents of being able to tersely describe paths are to a.) make the tool more nimble to use and b.) tolerate structure differences between input that ought to be considered insignificant for a given query.

To the second question: **proj** makes an effort to discover for itself the 1:M relationships between the various matched paths and makes the actual nesting relationship between them less important. If we did an in-order walk of a tree, and saw: `p, q, q, q, p, q, q, q`, then we can infer that there is a 1:M relationship between `p` and `q`, and we can know that the output table ought to be six rows, where there are three values of `q` for each of the two values of `p`. 

The drawback to this is that `p` needs to be discovered before q, and because this tool wants to stream data in O(1) space, we don't buffer up the `q`'s in the hope of figuring out this 1:M relationship.  A "self-join" is the remedy to this scenario, and it's in my mind to write that up.

So summing up, **proj** is a tool with a strictly command-line interface that:

1.) accepts four different formats: XML, JSON, CSV, and log files (with embedded JSON)
2.) reads the data with O(1) space, except for aggregations which is on the order of the domain of the chosen dimensions
3.) outputs computed columns using built-in operators and functions (e.g. +, string length, etc).
4.) has the usual aggregations: `sum`, `avg`, `count`, ...
5.) has SQL-like query operators, such as `distinct`, `sort`, `where`, `join`, and `pivot`.  Grouping, i.e. slicing, is inherent when using aggregations: they are the "non-aggregate paths".

Lately, I have been paying down the huge test debt, and getting close: just join, pivots, and all the negative (error-generating) test cases to go!  

No documentation yet.  Just source code and this wiki entry.  Sorry for that! 

Thank you for reading!

Brian Kramer

Arlette Data Consulting





