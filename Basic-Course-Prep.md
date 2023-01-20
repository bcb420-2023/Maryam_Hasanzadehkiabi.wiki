## Notes on General Course Prep Unit (Basic Course Prep)


Objectives:
* to learn basics of wiki (style, formatting, copyright, plagiarism prevention)
* to set-up and start journaling
* Data backup practices 
* Access to additional resources 

Estimate Duration:
Estimate Time: 2hrs
Actual Time: 3hrs

***

## Chapter 1 - About
- Original book created by Boris Steipe


## Chapter 2 - Wiki-editing

- using wiki as a course journal to document progress, tasks, questions and important things to remember 
- creating pages adding to correct category in own user page 
- 2.3 Task 1 completed!
- wikitext is not same as HTML, but can use
- wikitext uses CSS style 
- magic words
    - _TOC_
    - _NOTOC_
- creating a new page just insert a new link on wiki
- Wiki Editing Basics:
    - to **emphasize** 
    - to break line <br> use
    - to link use [[link]]
    - to line also can use [[name of link](The URL)]
    - use * for bulleted list
    - use #1 for numbered list
    - use ;term to write a term
    - use :definition to define a term
    - use 3 tildes ~~~ to give username
    - use 4 tildes ~~~~ to give username and date/time
    - use 5 tildes ~~~~~ to give only date/time
    - you can use HTML codes for special characters: &gt, &lt, &amp, &deg 
    - use <> to write in typewrite font: `Hello World!`
    - strike out a text use <string>Hello World!</string>
    - use <sup> to superscripts 
    - use <sub> to subscripts
- namespaces:
    - you can customized
    - limit editing power to certain pages only
    - you can use common prefixes for pages such as: User, Help, Talk, Template
    - pages without a prefix are in the main space
- categories:
    - you can add categories to a page 
    - you can create new categories using [[Category:BCB420-2023]]
    - do not add category tag
- subsection:
    - type subsection header and use =  to adjust size, more = makes it smaller 
     
     example: = Header,  ==  Subsection 1 ,  === Subsection 2
    - wiki makes a table of contents automatically 
- to go back to previous version of page: go to the page and top left click on revision
- use Namespaces to clearly specifiy different pages that follow the same pattern. For example if you have to use wiki for 2 courses you can determine which is for what by using [[User:/BCB420-Journal]], [[User:/BCB410-Journal]]. 


## Chapter 3 - Course journal format
- Header : header must have number (hard-code number so it doesn't change) 
- Objective: what is it that you are trying to do 
- estimate duration: write estimate time and the actual time it took 
- Procedure: write how you are completing the objective, what you are doing, steps taken 
    - write enough that you can later recreate what you were doing following these instructions and notes 
- Results: record different data used, the link and changes that occurred. Record what is important for your future self to be able to reproduce the same results. 
- conclusion: what does the results show? what does it mean?
- next steps: what do you have to do next?
- cross-references: cross reference to other pages in your wiki. 
    - you can use "anchors" to link on a page 
    - use <span id=“{something}”><\span> to anchor, and append #{something} 
-images:
    - only if absolutely necessary and not copyrighted images 
    - use compressed images: .gif , .jpg , .png , .jpeg  , .tiff
    - use 500 to 600 pixels wide for separation 
    - for stereo images use 6cm apart for points 
    - if asked to create images use stereo images always
- to code:
    - use GeSHi extension for coding always 

`for i in 1:10{
  a = 1
}`

`lorem`


## Wikitext Template

<!-- HTML comments will not be rendered by the wiki. -->

<div class="b1">
Sample Journal
</div>

<!-- To position the table of contents at a particular position, include -->
<!-- the __TOC__ "magic text" -->

{{Vspace}}

__TOC__

{{Vspace}}

<!-- BEGIN template for one entry -->
== <my activity> ==

;Objective
: text ...

<div class="time-estimate">
Time estimated: XXX h; taken XXX h; date started: 2017-MM-DD; date completed: 2017-MM-DD
</div>

===Progress===

;Activity 1
: Notes ...

;Activity 2
: Notes ...

=== Conclusion and outlook===

Describe ...

{{Vspace}}

<!-- END of template for one entry -->


<!-- BEGIN sample entry -->

== (Example Journal Entry) Explore Cytoscape ==

;Objective
: Write R code to generate a random network. Explore it with Cytoscape.

<div class="time-estimate">
Time estimated: 2 h; taken 4 h; date started: 2017-09-16; date completed: 2017-09-18
</div>

===Progress===

;R code for a random network.
: Cytoscape can read networks in [http://wiki.cytoscape.org/Cytoscape_User_Manual/Network_Formats#SIF_format SIF format]. Wrote the following code to generate N random nodes with random interactions and write them to file.

<div class="toccolours mw-collapsible mw-collapsed" style="width:800px">
My R code below ...
<div class="mw-collapsible-content">

<source lang="R">
N <- 15  # number of nodes
nMin <- 1 # minimum number of edges
nMax <- 5 # maximum number of edges
OUT <- "myRandomSIF.txt"


# Create N random strings from three uppercase characters
# First make more than we need, because some might not be unique ...
nodes <- character(2*N)

set.seed(161803)
for (i in 1:(2*N)) {
  nodes[i] <- paste0(sample(LETTERS, 1),
                     sample(LETTERS, 1),
                     sample(LETTERS, 1))
}
set.seed(NULL)

nodes <- unique(nodes) # throw away duplicates ...
nodes <- nodes[1:N]    # ... and keep only N

# Create SIF output
mySIF <- character()

set.seed(112358)
for (myA in nodes) {  # for each node
  for (i in 1:sample(nMin:nMax, 1)) { # for a random number of interactors ...
    myB <- sample(nodes, 1)           # ... randomly choose interactor ...
                                      # ... create record and apend to mySIF
    mySIF <- c(mySIF, sprintf("%s\tpp\t%s", myA, myB)) # myA, "pp", myB
                                                       # separated by tabs
  }
}
set.seed(NULL)

# write mySIF to file
writeLines(mySIF, OUT)
</source>

</div>
  </div>

;Install Cytoscape
: Straightforward installation of <b>Cytoscape 3.5.1</b> from http://www.cytoscape.org

;Visualize and explore options
*:Worked through an introductory tutorial from http://opentutorials.cgl.ucsf.edu/index.php/Tutorial:Introduction_to_Cytoscape_3.1-part2 Noteworthy: nodes can be coloured by attribute values.
*:Loaded my own SIF file with the File → Import → Network → File option. Explored various layout options and visualization styles. Manually added nodes and edges with the options one gets when ctrl-clicking on the canvas.

{{Vspace}}

=== Conclusion and outlook===

* Creating layouts, applying styles, adding nodes and edges with Cytoscape seems straightforward and creates evocative images.
* Analyzing and interpreting the network needs more thought. Need to explore ideas and tools for network analysis next - e.g. clustering tools, enrichment tools, motif discovery ...
* Next: write some code to create attribute values for nodes, import the values, and have Cytoscape style the nodes accordingly.

{{Vspace}}

----

<!-- Footnotes -->
==Notes and References==
<references />

{{Vspace}}

<!-- Category and Footer -->
[[Category:BCH441-2019_Journal]]

----

{{CC-BY}}

<!-- END -->


***



## Chapter 4
- Insights!
    - this is a separate journal go to [Insights!](https://github.com/bcb420-2023/Maryam_Hasanzadehkiabi/wiki/Insights!)
    - self-reflecting
    - what was important?
    - important things I want to remember for next time
    - 4.3 task 3 finished 
    


## Chapter 5
- this is a separate journal go to [Plagiarism Journal](https://github.com/bcb420-2023/Maryam_Hasanzadehkiabi/wiki/Plagiarism-Journal)
    - Full Disclosure Policy
    - how to properly cite sources
   
## Chapter 6

## Chapter 7

## Chapter 8

## Chapter 9


***

### Works Cited

Steipe, B. Modified: Isserlin, R. (2020-01-02) BCB420 - Computational System Biology. Retrieved 2023-01-20 from:

https://bcb420-2023.github.io/General_course_prep/wiki.html  

https://bcb420-2023.github.io/General_course_prep/ 

https://bcb420-2023.github.io/R_basics/

https://bcb420-2023.github.io/Bioinfo_Basics/

