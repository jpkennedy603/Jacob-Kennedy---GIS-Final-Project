## Jacob Kennedy - Geographic Information Systems for Public Informatics

Professor Wenwen Zhang, 
 December 10th, 2026

This repository outlines my research for the Geographic Information Systems Final Project. This research used datasets on gas station and car dealership locations in NJ, as well as the 2019 NJ Census tract data.

I was particularly interested in the relationship between gas station location and income and population density. I also wanted to see whether there was a pattern between gas station locations and car dealership locations.

My final research questions were as follows: 

1. What is the relationship between gas station location and population across municipalities in NJ?
2. Is there a correlation between a higher median income and higher gas station concentration?
3. Are gas stations located in proximity to car dealerships?

In order to map this data to investigate my research questions, I downloaded multiple datasets:

1) Gas Station location data, which I downloaded as a GeoJSON file from the New Jersey Department of Environmental Protection Bureau of GIS—last updated in September 2025.
2) Car dealership location data, which I downloaded as a GeoJSON file from ArcGIS.com, specifically from a map created by Melissa Hanson using SafeGraph—last updated in September 2024
3) 2019 Census Bureau data, which I downloaded as the block groups shapefile for the state of NJ, as well as Census data that was used for this project (income and population).


To make these datasets mappable, I needed to perform a spatial join between the gas station location data and the NJ municipality shapefile. I also needed to merge datasets a few times. Specifically, I needed to merge the gas station-with-municipalities file with the counts of gas stations in each municipality, and then merge this new file with Census income data.  


![Static Map 1 - Choropleth Map of Median Income by Municipality in NJ, with Gas station locations in Red.
](gas_location_NJ_Income.jpeg)



![Static Map 2 - Choropleth Map of Gas Station Counts in NJ per 10,000 people by Municipality.
](gas_per_10K_by_municipality.jpeg)



<iframe src='INTERACTIVE - nj_gas&dealership_by_population_and_income.html' width = '500' height = '500' ><</iframe>
