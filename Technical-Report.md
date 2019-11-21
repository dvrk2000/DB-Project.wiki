# Diabetes in the United States

### Project: DB-Project
Info-201: Technical Foundations of Informatics  
The Information School  
University of Washington  
Autumn 2019

David Wang  
Thomas Wu  
Viviannie Huang  
Bryanna Grant-Yoshimura  
&nbsp;
## **Introduction**

### Problem Situation
Every year the population of people with diabetes grows, and in recent years, this growth has increased rapidly [[1]](#References). Approximately 9.4% of people in the U.S. have diabetes, which is about 30 million people [[1]](#References). Diabetes has become a prevalent disease to the U.S., and this is starting to cause issues with those who are impacted because deaths from the disease and the cost of the disease are both rising to a concerning state. This puts a burden on the individual that is diagnosed and their families because diabetes has become a more difficult disease to handle. Two members of the group share a personal connection to family members with diabetes and have witnessed the difficulties of living with diabetes. While there is already political debate over reducing the cost of insulin, there is also concern about ways to prevent or maintain the disease by reducing the risk factors of diabetes.

### What is the problem?
One of the issues involving diabetes is the fatality rate of the disease. In 2015, diabetes was the seventh leading cause of death in the U.S. [[1]](#References). This is concerning considering how common diabetes is, and the fact that the U.S. is a leader in modern medicine. However, another issue with diabetes is the rising cost of the disease. It costs about $13,700 a year in medical expenses for people with diabetes, which is about 2.3 times more than people without diagnosed diabetes [[1]](#References). If the amount of people with diabetes continues to rapidly increase, then this could be detrimental to the U.S. population.

### Why does it matter?
Diabetes is a fairly common illness in the U.S. The fact that it is a common form of death in the U.S. is concerning because there is a variety of ways for people to maintain their diabetes, mainly though the form of pills and/or insulin. However, the cost of maintaining diabetes has become very expensive, making medicine less attainable for people with diabetes. Because the issue of the rising cost of healthcare and the increasing rate of deaths by diabetes concerns a much larger political issue, the least we can do is find ways to reduce people’s risk factors of getting diabetes through careful analysis of possible causes of diabetes.

### How will it be addressed?
Some of the risk factors for diabetes are obesity and physical inactivity [[3]](#References). Maintaining a higher weight in combination with reduced physical activity is a risk to develop diabetes and a risk for those who are already diabetic [[2]](#References). By showing an accessible visual correlation of the two risk factors in comparison with the rate of diabetes, we are hoping to enlighten people to start changing towards a healthier lifestyle in order to reduce the likelihood of diabetes and complications from diabetes. No one is exempt from the diagnosis of diabetes, and with the steady rise of unhealthy lifestyles in the U.S., we are hoping to spark a change and reduce the amount of people that have to deal with the burden of expensive medical costs and health complications.

&nbsp;
## **Research Questions**
* Is there a relationship between the rate of diabetes and the rate of obesity and physical activity?

* If there is a relationship between diabetes and the rate of obesity and physical inactivity, then what can people do to reduce the risk of diabetes?

&nbsp;
## **The data sets**

The large data set of diseases from the Center for Disease Control (CDC) which are broken down to the three data sets are diagnosed diabetes, obesity and physical inactivity. Each data set has the same format, here is the description of the data set:

#### * 2016 Diagnosed Diabetes

Link: https://gis.cdc.gov/grasp/diabetes/DiabetesAtlas.html#

#### * 2016 Obesity

Link: https://gis.cdc.gov/grasp/diabetes/DiabetesAtlas.html#

#### * 2016 Physical Inactivity

Link: https://gis.cdc.gov/grasp/diabetes/DiabetesAtlas.html#
***
The data sets were collected in 2016 from CDC's Behavioral Risk Factor Surveillance System (BRFSS), and the US Census Bureau's Population Estimates Program was used to obtain county-level estimates of diagnosed diabetes, obesity, and physical inactivity and published on the Center for Disease Control (CDC). This data set is to provide state-specific information on behavioral risk factors and preventive health practices. In this data set, there are 3,226 observations and 5 variables. Each county of each state represents an observation and there are five variables for each observation including States, County FIPS, Percentage, Lower limit and Upper limit. All data sets are clean and organized, so we didn't need reshape it too much. We just left joined each data set and compared them to each other. For the missing values, which are represented by the symbol NA, we used na.rm to exclude missing values from analyses.

The data set is a state-based telephone survey of the adult population aged 18 years or older. The telephone survey was self-reported and one of the advantages of self-reported data is that it can be easy to collect. The self-reports can be made privately or anonymously to protect sensitive information and perhaps promote truthful responses. Similarly, the closed questions of the self-reported dataset are quantifiable which can be summarised as tables and graphs and compared. However, self-reported data has limitations. People are often biased when they report on their own experiences, so they are more likely to report experiences that are considered to be socially acceptable which can lead to giving untruthful responses.

&nbsp;
## **Information Visualizations**
Since diabetes has become prevalent in the U.S., we are interested in presenting a broader picture. Throughout the visualization process, we are trying to show a correlation, and prove that physical inactivity and obesity are a risk of developing diabetes, and a risk for those who are already diabetic. The first visualization is a heatmap. The heatmap enables us to assess the co-occurrences of nominal values and demonstrate in one picture the variations in rates across county lines. Also, heatmaps are a great way of using hues to distinguish differences in data, and easily show the geographical locations of the data. The default system will give a broader picture of the overall situation of diabetes in the U.S. We developed the map using each county’s FIPS code. Due to the large number of counties in the U.S., the map looks a little bit overwhelming; therefore, we allow users to examine each state through a dropdown. However, utilizing hue to show variances in data is less accurate for human perception and visualization and may not be accessible to people experiencing visual challenges. To overcome this issue, in the more detailed subdivision of the visualization, adding a bar chart allows users to view the same data more comfortably and reasonably with the error bound to show the bias from the subjective survey. The bar chart’s x-axis is county names and y-axis is percentage. Since there are many counties, we’ve decided that it’s better for the user experience if we generate 12 random counties per state. In the final project, we will have a button that generates more counties, and counties that will be highlighted in the heatmap.

&nbsp;
## **Technical Description of Shiny Application**
The application was built first using an analysis.R file. This file holds four main functions in order to ease the process of creating visualizations. One function allows for consistency across each dataset that is uploaded for the project. This function changes string values to numerical values, provides the proper arguments when reading csv files, and renames a few columns. This is useful because all three of the datasets use the same column names and types of data. Another function allows us to create the heatmaps consistently as well. The same goes for a function to make the bar charts consistently. Finally, there is a function that obtains each state in the data.
The data was uploaded using the read_csv() function to read the csv files. The libraries used were “tidyverse,” “dplyr,” “stringr,” “ggplot2,” “rsconnect,” “shiny,” “usmap,” “tidyr,” and “shinytheme.” These were all crucial to creating the Shiny application. The code was organized using four different R script files. The analysis.R file, as previously mentioned, is for the functions. The db_server.R is for the code related to creating the server. The db_ui.R file is for the code related to creating the user interface. Finally the app.R file is to run and launch the Shiny application.

&nbsp;
## **Conclusion**
The overall strengths of this project is that we have good, relevant data that is related to a meaningful topic. Our data was collected in 2016 by the Center for Disease Control (CDC) and measured diabetes, physical inactivity, and obesity at the county level. The CDC is a reliable source for national data collection. Also, diabetes is a rising concern for the U.S. population and involves major political issues like the well-being of the U.S. population and the rising cost of health care. The overall weaknesses of this project is that this data is based on a self-reported telephone survey and that the CDC already produced visualizations similar to ours. There are limitations when it comes to self-reported data conducted over the phone. People could have lied in order to provide answers they thought the surveyors wanted or they thought made them seem better, which is a form of response bias that is often acknowledged. Additionally, the CDC created their own visualizations to show their data, which may make our data analysis seem less significant. The main lessons that the team learned during this process is that teamwork makes the dream work. Collaborating in person makes the project more cohesive and easier to do because we can talk through obstacles and ideas together.

&nbsp;
## **References**
[1] Diabetes Research Institute Foundation. (n.d.). Diabetes Statistics. Retrieved from
https://www.diabetesresearch.org/diabetes-statistics

[2] National Institute of Diabetes and Digestive and Kidney Diseases. (n.d.). Current Burden of
Diabetes in the U.S. Retrieved from
https://www.niddk.nih.gov/health-information/communication-programs/ndep/health-professionals/practice-transformation-physicians-health-care-teams/why-transform/current-burden-diabetes-us

[3] National Institute of Diabetes and Digestive and Kidney Diseases. (n.d.). Symptoms & Causes of
Diabetes. Retrieved from
https://www.niddk.nih.gov/health-information/diabetes/overview/symptoms-causes

&nbsp;
## **Appendix 1: Data Dictionary**

The large data set of diseases from the Center for Disease Control (CDC) which are broken down to the three data sets are diagnosed diabetes, obesity and physical inactivity. Each data set has the same format, here is the data dictionary:

| Variable Name | Description | Data Type | Measurement Type |
| ----------- | ----------- | ----------- | ----------- |
| County | Each county in each state | String | Categorical |
| State | Each state in the US | String | Categorical |
| CountyFIPS | A five-digit Federal Information Processing Standards code which uniquely identified counties and county equivalents in the United States | Integer | Categorical |
| Percentage | A proportion | Double | Continuous |
| Lower Limit | Lower limit proportion | Double | Continuous |
| Upper Limi | Upper limit proportion | Double | Continuous |

&nbsp;
## **Appendix 2: Reflections**
* Thomas Reflection:
>The hardest thing for our project is that we spent our time and effort on our proposal and we got so frustrated with the grade and feedback. Because our dataset did not meet the requirement, we had to start over the project and redirect our goals again. I was glad our teammates were all stayed in a positive attitude and dived into the new project right away. It is my first group coding project. This project strengthens my ability to using and modifying through Github. Although sometimes I really feel aimless, I appreciate that I have teammates that are responsible and can always pull me back.

* David Reflection:
>I believe every one of us feels frustrated for what we got in the proposal, but it did not affect our passion for putting the best for completing this project. I am the main coder for this project. This project stretches my ability in utilizing Rstudio for designing the UI or arranging the web page layouts. Because our datasets are collected by the CDC in a survey, it is easy to group by the information we need. When we were discussing the details about visualizations and general layout, everyone was sharing ideas. It’s good to be in a team. Everyone has their strength and together we achieve greater goals.

* Bryanna Reflection:
>The hardest part about this project was definitely the fact that we became very invested into our original idea, only to have to switch it. This was really frustrating, but also showed me how great this group is. Even though we were all stubborn and really wanted the original idea to work, we found a way to communicate and find a new idea that was still meaningful to us. I think in the future we would all find a way to make the idea we had work sooner than later in order to prevent excess stress. This project has challenged me immensely. As my first programming class, I still struggle a lot with understanding how to code and it takes me a long time to complete one problem. I am happy that I can lean on my teammates to help me when things become challenging and allows me to utilize my strengths as a thinker and writer, but also practice my weaknesses.

* Viviannie Reflection:
>The most frustrating part of this project is that we didn’t use our original idea because we didn’t meet the requirements of data set and we didn’t get the proposal’s score corresponding to our efforts. I believe that we are not satisfied with this result, so we start over the project and we spent a lot of time looking for new data sets. For this situation, I appreciated that my teammates didn’t give up and stayed in a positive and enthusiastic attitude on this project. In the process, we experienced a lot of difficulties but each teammate maximizes their strengths and helps each other when there are challenges.

&nbsp;
## **Appendix 3: Use of Envisioning Cards**
The envisioning cards were used to help explain the problem situation and datasets of the project. The direct stakeholders card  and the indirect stakeholders card were used to help identify who the direct and indirect stakeholders were in the situation. The future stakeholders card was used to figure out why this topic matters. The long-term health and well-being card was used in order to understand how the use of this data could provide benefits to people by showing a relationship between physical inactivity and obesity in order to possibly reduce risk factors for diabetes.

The envisioning cards were used to explain the project situation and explore the data set, so we describe the data set in four different envisioning criteria. Diabetes complications are debilitating, costly, and sometimes deadly and our data set is to monitoring and tracking disease trends and reverse the diabetes epidemic in the United States. From the stakeholders, combine each data set which can analysis that diabetic patients may be the direct stakeholders and the potential patient with diabetes may be indirect stakeholders. Also, the Americans can be future stakeholders which can connect to the next perspectives - time. The time helps us to consider the longer-term implications of the data set, so the public health professionals and communities can use these data sets to focus their diabetes prevention and control efforts on areas of greatest need. On the value criterion, which emphasizes the impact of technology on human values. These data set can better manage diabetic patients' condition by clinical care recommendations and preventive care practices are essential to better health outcomes for people with diabetes. Lastly,  pervasiveness criterion emphasizes systemic interactions and our data sets are interactive with health education, medicine and health care. For example, preventive care practice is diabetes self-management education, which can teach people how to manage the disease with certain self-care behaviors. 

The strengths of our data sets are to make a preventive care practice for improving medical care for people with diabetes and reverse the diabetes epidemic in the United States. The weakness is that our data sets only come from 2016 and this is not enough for long-term development. Summarizing the above description and refer to the data dictionary, we understand the development and human value through the envisioning cards. Therefore, we describe the variables in a simple and clear way to let the data sets be integrated to help us develop in the future.