# Overview
# Project Setup
# Syllable Statistics
This following cells produce 2 dataframes: `scalar_df` and `mean_df`.
 - `scalar_df` is a vertically stacked dataframe of scalar values measured during the extraction step, aligned with the model_labels and timestamps. The shape would be (sum_of_session_frames, 31). To view all the measured scalars, print(scalar_df.columns)
   - This dataframe can be used to plot the scalar feature values for any session over time.
 - `mean_df` is a dataframe of the average syllable-scalar values for all the features included in `scalar_df` grouped by the resorted syllable labels, model groups and uuids.
   - This dataframe will be used to plot mean syllable statistics and perform hypothesis testing.
 
# Interactive Syllable Labelling
<!---PhotoISL-->
Use this interactive tool to assign behavioral labels and short descriptions to syllables by observing the crowd movies and the Syllable Info table.

Instructions
- Run the following cell to launch the interactive Syllable Labelling Tool.
- Select a syllable from the `Syllable` dropdown menu to view the associated crowd movie and syllable info.
- Use the `Playback Speed` slider to adjust the crowd movie playback speed to better observe the behavior associated with short/fast syllables.
- Enter the syllable label in the `Syllable Name` field and desired description in `Short Description`.
- Click `Save Setting` to save the syllable label and description for later analysis.
- Use `Next` and `Previous` to navigate between syllables and the syllable label and description will be automatically saved when using these buttons.
# Interactive Syllable Statistics Graphing
Use this interactive tool to plot different syllable statistics and their differences in the modeled groups. The dendrogram displayed below the statistics plot represents the hierarchically sorted pairwise distances between the given model's autoregressive matrices representing the syllables.

Usage
- Run the following cell to launch the Interactive Syllable Statistics Tool.
- Select the parameters from the dropdown menus to control the graph. 
    - If you select `Difference` from the `Sorting` dropdown menu, the syllables will be sorted by the value difference between two groups and additional menus will appear for statistical testing to test whether the differences between groups are significant.  
    - If you select `group` from `Grouping`, the mean of all the sessions within each group will be plotted in the graph.
    - If you select `SessionName` or `SubjectName`, you can select multiple sessions/subjects in the `Sessions` menu by holding down CTRL/COMMAND key. you can click on the legend items to selectively hide the corresponding data points.
    - If you have label the syllables, you can use specify the syllables you want to plot in the `Syllable to Display` field, such as "run", "walk" etc. The text input is not case-sensitive.
- Select a threshold criterion from the "Threshold By" dropdown menu. Use the Thresholding Slider to include syllables with statistics within a specific value range.
- Hover over the circle data points to display a pop-up window with additional syllable metadata.

# Syllable Transition Analysis

Use this tool to explore the behavioral transition space of your modeled groups. Find sequences of behavior,e.g. bigrams/trigrams, at different usage/transition probability ranges, and gain a better understanding of the differences across your modeling groups.
 
Select the parameter(s) from the dropdown menus and run the cell again to plot the updated plots.
Hover over the edges and nodes to display the edge colors and syllable info.


Usage:
- Run the following cell to launch the Interactive Syllable Transition Graphing Tool.
- Use `Graph Layout` DropDown Menu to specify the graph layout and `Node Coloring` to specify the scalar value the node colors are based on.
- Use the `Threshold Edge Weights` slider to select a range for syllable transition probabilities to display in the graphs.
- Use the `Threshold Nodes by Usage` slider to select a range for syllable usages to display in the graphs.
- Use the `Threshold Nodes by <lorem ipsum>` to select a range for `<lorem ipsum>` to display in the graphs.

**Note: Nodes outside the threshold will be hidden.**
