
AIM

To study and implement real-world and interactive visualization techniques using Python.

THEORY
Treemap (plotly.express.treemap)

A Treemap is used to represent hierarchical data using nested rectangles. The size of each rectangle depends on its numerical value such as budget or sales. It is a better alternative to a pie chart when there are many categories because it uses space more efficiently.

Algorithm
Take categorical or hierarchical data along with numerical values
Divide the total available space into rectangles
Assign colors, labels, and sizes based on values
Display the nested rectangles clearly
Explanation of Commands
px.treemap(...) – Creates the treemap visualization
path=['Department'] – Defines the hierarchy of categories
values='Budget' – Sets the numerical column used for rectangle size
Dendrogram (scipy.cluster.hierarchy)

A Dendrogram is a tree-like diagram used in hierarchical clustering. It helps in showing how data points are grouped together based on similarity. The height of the branches shows the distance or difference between clusters.

Algorithm
Calculate the distance between all data points
Merge the two closest points into one cluster
Recalculate the distance between the new cluster and remaining points
Repeat the process until all points form one large cluster
Explanation of Commands
linkage(data, method='ward') – Performs hierarchical clustering using Ward’s method
dendrogram(linked) – Draws the tree structure of clustered data
Venn Diagram

A Venn Diagram shows the relationship between different sets using overlapping circles. The common area shows shared elements, while separate areas show unique elements.

Algorithm
Take Set A and Set B
Find common elements (intersection)
Find unique elements of each set
Draw circles with overlapping areas and labels
Explanation of Commands
venn2([A, B], set_labels=...) – Creates a Venn diagram for two sets and shows their relationship
Sankey Diagram (plotly.graph_objects.Sankey)

A Sankey Diagram shows the flow of data, money, energy, or people from one stage to another. The width of each connection is proportional to the amount of flow.

Algorithm
Define all stages as nodes
Define the connection between nodes using source, target, and value
Arrange the nodes for better visualization
Draw flow bands with width based on values
Explanation of Commands
go.Sankey(...) – Creates the Sankey diagram
node=dict(label=...) – Defines the stages or checkpoints
link=dict(source, target, value) – Defines the flow between stages
3D Scatter Plot (plotly.express.scatter_3d)

A 3D Scatter Plot is used to study the relationship among three numerical variables using X, Y, and Z axes. It helps in identifying clusters and patterns in three dimensions.

Algorithm
Select three numerical variables
Map them to X, Y, and Z axes
Plot each row as a point in 3D space
Allow interactive rotation for better analysis
Explanation of Commands
px.scatter_3d(df, x=..., y=..., z=...) – Creates an interactive 3D scatter plot using selected columns
Radar Chart (plotly.graph_objects.Scatterpolar)

A Radar Chart, also called a Spider Chart, is used to compare multiple variables from a central point. It is useful for performance analysis and skill comparison.

Algorithm
Create circular axes for each category
Set a scale for values from center outward
Plot values on each axis
Connect the points to form a polygon
Explanation of Commands
go.Scatterpolar(...) – Creates a radar chart using polar coordinates
r=values – Sets the numerical values for radius
theta=skills – Sets the category names around the circle
fill='toself' – Fills the shape formed by connected points
CONCLUSION

In this experiment, advanced and interactive visualization techniques were successfully studied using Python. Visualizations like Treemap, Dendrogram, Venn Diagram, Sankey Diagram, 3D Scatter Plot, and Radar Chart helped in understanding hierarchical data, clustering, relationships, data flow, and multi-variable comparisons.

These techniques are more powerful than basic charts because they help in analyzing complex systems and real-world situations more effectively. Learning libraries like Plotly and Scipy improves data storytelling and supports professional-level data analysis.
