# 383-Group3
---
Exploring NASA's [Meteorite Landings dataset](https://data.nasa.gov/dataset/meteorite-landings).

## Members
* Alex Gonzalez Bensen
* Marcelo Villalobos Diaz
* Ryan Matsuo
* Rob Stanford

# Group Presentation
[Panopto Link](https://csumb.hosted.panopto.com/Panopto/Pages/Sessions/List.aspx?folderID=87e52eb1-f894-42bc-a34e-b303002e34e5)

# Report
---

## Project Idea and Introduction

In this project, we are going to analyze patterns in meteorite landings using the NASA Meteorite Landings dataset. The goal is to explore different factors such as year, location (latitude and longitude), type of meteorite, and whether the meteorite was found or observed falling. 

One objective is to predict the mass category of a meteorite based on its features. This will allow us to experiment with supervised learning models like classification. The project also involves data wrangling, cleaning, exploratory data analysis, visualization, and initial steps toward building a machine learning model.

---

## Dataset Description, Goal, and Predictors

**Dataset Source:** [NASA Meteorite Landings Dataset](https://data.nasa.gov/dataset/meteorite-landings)  
**Size:** ~34,000 meteorite landings  
**Format:** CSV

**Prediction Goal:**  
We plan to predict the mass category (mass binned into XS, S, M, L, XL, XXL) based on other meteorite features.

**Features (Predictors):**
- **year:** Year the meteorite was found or observed falling.
- **reclat:** Latitude where the meteorite landed.
- **reclong:** Longitude where the meteorite landed.
- **recclass:** Type/class of meteorite.
- **fall:** Whether it was 'Fell' or 'Found'.

**Target:**
- **mass_category:** The binned mass group (XS, S, M, L, XL, XXL).

---

Using data provided by the NASA Meteorite Landings dataset, we built machine learning models and conducted several experiments to explore and predict various aspects of meteorite behavior. In our first experiment, we developed a classification model to predict the mass categories of the next 1,000 meteorites. The results showed that the majority of predicted meteorites fell into the "extra small" (XS) mass category, with "medium" (M) mass following closely behind. This suggests that most future meteorites are likely to be relatively small, with fewer falling into the larger mass categories such as "large" (L), "extra large" (XL), or "extra-extra large" (XXL).

The second experiment focused on predicting the geographic landing locations of the next 1,000 meteorites using a Random Forest regression model. After cleaning and preprocessing the data, we used mass and year as input features to estimate future latitude and longitude coordinates. This approach allowed us to generate plausible global landing positions based on learned patterns from the dataset.

In the final experiment, we extended our location prediction approach by evaluating multiple regression models Random Forest, Gradient Boosting, Ridge Regression, and Support Vector Regression within a time series framework. By extracting statistical and trend-based features from sequential meteorite coordinates, we trained each model to predict the next landing location. We assessed their performance using Mean Squared Error (MSE) and Mean Absolute Error (MAE), ultimately selecting the model with the lowest combined error as the most accurate predictor.

---
## Conclusion
Through this project, we gained valuable experience in building machine learning models, evaluating them using quantitative metrics, and applying them to real-world datasets. We also learned the importance of thorough data cleaning, thoughtful feature engineering, and the need to validate model performance using proper evaluation techniques. Overall, this project gave us practical insight into both the challenges and possibilities of predictive modeling in a scientific context.