PROJECT ROADMAP
===============

**It’s A Boy** is my first attempt to put my growing knowledge of the D3.js library into action. I have chosen a dataset from the United Nations Statistics Division that provides monthly totals of births in the United States from the years 1969–2009. The first project milestone will be complete when a user can transform a SVG generated chart to dynamically display monthly birth totals in the user’s chosen year. 

Philip Robert’s excellent discussion of the distinction between [imperative and declarative programming](http://latentflip.com/imperative-vs-declarative/) was a key to understanding D3’s declarative approach to visualizations. D3 removes the need for the programmer to answer complex 'how' questions, instead it requires high-level descriptions of what you want the visualization to be. 

With commit [#2](https://github.com/nkabrown/its-a-boy/commit/238e29bffd206dc1cb8b21df14512ec7d61ed0de) I reached my initial goal of generating a static SVG bar graph using a hard-coded sample from my dataset. I employed an ordinal scale to map the set of months to the x-axis and a quantitative scale to map the monthly birth values to the y-axis. All of the graph’s containers and shapes were generated in SVG, on the fly, by the D3 library.
