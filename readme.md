Data Science and Machine Learning: Individual Project. 
Project Title: Sediment type and benthic communities 

Paper associated: "Dataset of macrobenthic species, organic matter content and grain-size distribution in surficial seafloor sediments in outer continental shelf, pockmark fields and Capbreton Canyon tributaries in the southeastern Bay of Biscay" (https://www.researchgate.net/publication/355192928_Dataset_of_macrobenthic_species_organic_matter_content_and_grain-size_distribution_in_surficial_seafloor_sediments_in_outer_continental_shelf_pockmark_fields_and_Capbreton_Canyon_tributaries_in_the_so).

Dataset associated: https://data.mendeley.com/datasets/hvnzwfvsm7/2

Citation: Rodriguez, J German; Garmendia, Joxe Mikel; Muxika, Iñigo; Quincoces, Iñaki; Galparsoro, Ibon (2021), “Dataset of macrobenthic species, organic matter content and grain-size distribution in surficial seafloor sediments in outer continental shelf, pockmark fields and Capbreton canyon tributaries in the southeastern Bay of Biscay ”, Mendeley Data, V2, doi: 10.17632/hvnzwfvsm7.2



Description: 
Project looks at biological parameters (Total abundance, total biomass, species richness and species evenness), in different sediment percentages (sand, mud, organic matter, gravel percentage). 

Information and methods:
 
Data sheets were combined and calculations of total abundance (addition of density column for each grab), total biomass (addition of biomass column for each grab), species richness (count of taxa with density above 0) and species evenness (using density column, Pielou's J and Shannon diversity index) conducted, to form the edited data document. 
Code was run in VS code using jupyter notebook. 

This data contains grab data from 107 stations. 
There were six years studied: 2010, 2011, 2012, 2013, 2019 and 2020. 
Sediment characteristics were noted.


Installation: 
Download the files from github (Ind_proj and grab_data (contains: edited_data_benthic, Macrobenthos2010, Macrobenthos2011, Macrobenthos2012, Macrobenthos2013, Macrobenthos2019, Macrobenthos2020, SedimentCharacteristics), including the edited data file. 

Install dependencies (pandas as pd, numpy as np, seaborn as sns, matplotlib.pyplot as plt, sklearn.decomposition import PCA, pandas.plotting import scatter_matrix, sklearn.preprocessing import StandardScaler, sklearn.ensemble import RandomForestRegressor, sklearn.tree import DecisionTreeRegressor, plot_tree, sklearn.model_selection import train_test_split, sklearn.linear_model import LinearRegression, pathlib import Path, scipy.stats import spearmanr, and run application. 

Code to retrieve data: 
edited_data = pd.read_csv("grab_data/edited_data_benthic.csv")

#envirnmental data dataframe
environment = edited_data[['Sand_percentage', 'Gravel_percentage', 'Mud_percentage', 'Organic_Matter_percentage']].copy()

#Biological dataframe
biological = edited_data[['Total_Abundance', 'Total_Biomass', 'Species_Evenness', 'Species_Richness']].copy()


Output should be: correlation matrix, pairwise scatter plot, histograms, linear regression graphs, scree plot, PCA, Spearman's rank. 
