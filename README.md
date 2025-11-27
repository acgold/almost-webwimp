# **W**ater-balance **M**odeling **P**rogram - **Py**thon implementation of Thornthwaite-Mather methods (WMP-Py)

WMP-Py is an implementation of a Thornthwaite-Mather water-balance model that aims to reconstruct the outputs from the Web-based, Water-Budget, Interactive, Modeling Program ([WebWIMP](http://cyclops.deos.udel.edu/wimp/public_html/index.html)) using open and reproducible methods. 

> **Note:** This project is not affiliated with or endorsed by the creators of
WebWIMP. All code in WMP-Py is original.

# Background
The WebWIMP tool produces a *"climatically-averaged, monthly water balance for virtually any terrestrial location of interest"*. This tool has been widely used in the scientific literature, and its outputs are currently used by the US Army Corps of Engineers' [Antecedent Precipitation Tool](https://github.com/erdc/Antecedent-Precipitation-Tool) to estimate "wet" and "dry" months. 

Although WebWIMP provides a general methodology for its water balance outputs, some details about the underlying data and methodology are not publicly documented. This section breaks down the knowns and unknowns of the WebWIMP methodology.

### Knowns:
- It uses "climatically averaged" values of temperature and precipitation.
- The spatial resolution is 0.5 degrees, which is a common grid used by [Wilmott, Matsuura, and Collaborators](https://climate.geog.udel.edu/html_pages/download.html). 
- The water balance is calculated using a modified Thornthwaite methodology, cited as [Wilmott et al., 1985](https://weather.unl.edu/~crowe/pubs/Willmott_etal_JClimatology_1985.pdf).

### Unknowns:
- The specific dataset from Wilmott, Matsuura, and Collaborators.
- The time range used to create the climatically averaged values.
- Specific equations used to **1)** partition precipitation into rainfall or snow, and **2)** temperature values to estimate snowmelt.

# Methods
I created a Thornthwaite-Mather monthly water balance model and compared results to WebWIMP outputs at select locations.  

## Data
WMP-Py can be adapted to any monthly dataset containing temperature and precipitation, but it was developed using the same input data as WebWIMP, which is the [**Terrestrial Air Temperature and Precipitation: Monthly and Annual Climatologies Version 3.02**](https://climate.geog.udel.edu/html_pages/README.ghcn_clim2.html) (2001). The temperatue and precipitation values from this dataset match those shown on WebWIMP. Testing was performed only on points within the dataset that were within the United States of America.

This dataset of global monthly and annual climatologies at 0.5 degree grid resolution uses **input data between 1950 and 1999**.

## Water-balance
A modified Thornthwaite-Mather methodology was used to estimate a full water balance, following similar methods to [Wilmott et al., 1985](https://weather.unl.edu/~crowe/pubs/Willmott_etal_JClimatology_1985.pdf). This methodology assumes a max soil-water holding capacity of 150 mm, uses a simple snowpack model, and uses only on temperature and latitude to estimate potential evapotranspiration. 

The partitioning of precipitation as rain and snowfall deviated from those described in Wilmott et al., 1985 because that partitioning did not appear to match WebWIMP output values. Instead, I used a spline interpolation of average monthly temperature to create a quasi-daily temperature time series over one synthetic year, and then followed methods from Wilmott et al., 1985 in partitioning average daily precipitation as snow if the daily temperature was less than -1 degree Celsius.


# Comparison with WebWIMP

WMP-Py provides additional information about how water balance values may be estimated within WebWIMP, but water balance results from WMP-Py deviate slightly from WebWIMP because the methodology and code underlying WebWIMP is not publicly available.


