Here is a description of the automation I have devised.

**Two things to keep in mind:**

Firstly, the steps may seem complex but consider the amount of human effort and time involved just in drawing on a screen (but still by hand) all of the objects that need to be assembled, let alone complications of coordinating individuals' activities, making changes endemic in design and so on. More simply consider the differences between making a product catalogue for a print run and creating a website, but then magnify them for wider scope, different interests, more constraints and geometrical complications of 3D space.

Secondly, I find it useful to think of building design like this. There is a net of fixed size that can accommodate a volume to be placed on a site. Its size may be determined by site area, height restrictions, maximum permitted development, budget and so on, but it has no preconceived shape. The net is to be filled with objects needed to fulfill the objective (hotel, hospital, whatever). As objects, their relationships and size options are identified, the net is forced into more recognisable shape that can pushed and pulled for better aesthetic effect without abusing previously established design criteria.

**Step one**

The nameset has been assembled to identify one or two products each at the end of trails that lead back to the big idea (of a hotel in the example). Each trail determines the hierarchy of the 3D object containers the software will produce and help provide the means to automatically position them (much like html elements relatively positioned in a website). The first step is to analyse the nameset in this way, from top down, filtering out name types like "Groupings" that are included as adminstrative, semantic or navigational aids. The result is a "_nodesArray_".

**Step two**

The _nodesArray_ determines the nesting of the digital objects that provide the interaction. (Adding an extra bed automatically increases the size of the whole building.) Only object containers for products such divan and headboard take up their dimensions.

**Step three**

If products are to be assembled to form a product combination like a bed then each product is "floated" into position. In simple terms products nuzzle up next to the previous in sequence.

**Step four**

The _nodesArray_ is reversed to pick up margins that have been set around products or product combinations or for object containers to accommodate walls, floors and other elements or regulatory requirements. Working from bottom up the object containers progressively expand to accommodate new dimensions of the one before.

**Step 5**

Clones ... being developed










