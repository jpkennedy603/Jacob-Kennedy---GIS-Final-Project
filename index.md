## Jacob Kennedy - Geographic Information Systems for Public Informatics

Professor Wenwen Zhang, 
 December 10th, 2026

This repository outlines my research for the Geographic Information Systems Final Project. This research used datasets on gas station and car dealership locations in NJ, as well as the 2019 NJ Census tract data.

I was particularly interested in the relationship between gas station location and income and population density. I also wanted to see whether there was a pattern between gas station locations and car dealership locations.

My final research questions were as follows: 

1. What is the relationship between gas station location and population across municipalities in NJ?
2. Is there a correlation between a higher median income and higher gas station concentration?
3. Are gas stations located in proximity to car dealerships?

To map this data to investigate my research questions, I downloaded multiple datasets:

1) Gas Station location data, which I downloaded as a GeoJSON file from the New Jersey Department of Environmental Protection Bureau of GIS—last updated in September 2025.
2) Car dealership location data, which I downloaded as a GeoJSON file from ArcGIS.com, specifically from a map created by Melissa Hanson using SafeGraph—last updated in September 2024
3) 2019 Census Bureau data, which I downloaded as the block groups shapefile for the state of NJ, as well as Census data that was used for this project (income and population).


To make these datasets mappable, I needed to perform a spatial join between the gas station location data and the NJ municipality shapefile. I also needed to merge datasets a few times. Specifically, I needed to merge the gas station-with-municipalities file with the counts of gas stations in each municipality, and then merge this new file with Census income data.  


![Static Map 1 - Choropleth Map of Median Income (in $ USD) by Municipality in NJ, with Gas station locations in Red.
](gas_location_NJ_Income.jpeg)


This map highlights areas of low reliability (CV > 40) in black with a hatched pattern, and areas with no information in gray. As this map shows, many gas stations are concentrated in the Northeastern region of the state, near the NJ/NYC border. Many of these areas are shaded in blue and green, indicating they have a lower median income based on census data. Another cluster of gas stations is situated in the Southwestern part of NJ, bordering Philadelphia. In many Central regions of the state, where the average income is between $119K and $250K, there is a lower concentration of gas stations. Based on these locations, it appears that gas stations are concentrated in more urban areas, or more populated areas near highways. To investigate this further, a second, normalized map was created to show the gas station count by population density.


![Static Map 2 - Choropleth Map of Gas Station Counts in NJ per 10,000 people by municipality.
](gas_per_10K_by_municipality.jpeg)


As mentioned previously, this map shows the gas station spread per 10,000 people. While the first map indicates a hyper-concentration of gas stations in urban areas (North NJ, Philadelphia area), the normalized version appears much more scattered than initially expected. Because the ratio was calculated by dividing the number of gas stations per municipality by the population (then multiplying by 10,000), Areas with a low gas station count and low population (like in the South-Central part of the state, also known as the 'Pine Barrens') tended to have a high gas station count per 10,000 people. 


<div style="display: flex; justify-content: center; width: 100%;">

  <iframe
    src="INTERACTIVE - nj_gas&dealership_by_population_and_income.html"
    width="800"
    height="600"
    style="border: none;"
    title="NJ Gas Stations and Dealerships Interactive Map">
  </iframe>

</div>

The above is an interactive map that synthesizes all the data I analyzed. With 3 prominent layers, the map enables a choropleth layer of median household income in NJ, gas station locations, and car dealership locations. Upon hovering over each gas station or dealership point, the map displays the site name and the town (or county, if applicable). When hovering over each municipality, the map displays the census tract name. Upon clicking it, the population, median income, gas station count, and density per 10,000 people are also shown. The gas stations are shown in red points, and the car dealerships are shown in navy.

When all layers are activated, it can be seen that the placement of gas stations and car dealerships in NJ are very correlated. While there are fewer dealerships than gas stations, there is also a concentration of car dealerships in highly populated regions (North NJ and the Philadelphia area) compared to areas in South Central NJ (the Pine Barrens). Additionally, many of the points form a line on the map, indicating they are along the same road. 

