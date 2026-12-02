<img width="712" height="429" alt="Region_vs_Difference_Boxplots" src="https://github.com/user-attachments/assets/74b381ef-628a-4489-b7e6-7b4d0294a19e" /># Personal-Dataset-Project
## Motivation
I've played baseball my whole life. My earliest memories of baseball aren't of playing baseball, but of going to Oakland Coliseum to watch my hometown team play another close game against the SF Giants. These memories have led me to ask: Why do some teams seem to win more at home than away, and what factors, such as elevation, region, and fan environment, might help predict which teams have a stronger advantage at home? To answer this, I examined MLB home and away records from the last 5 seasons and measured each team's home-field advantage as the difference between its home and away win percentages. I then tested whether a stadium's region, elevation, and fanbase toxicity could predict the size of that advantage. 

## Data Processing
To get the MLB home and away records, I used TeamRankings, which gave me this data from the last 5 years. To get ![Uploading 



## Analysis

This visualization shows the boxplot distribution of the difference in home vs. away win percentage by stadium location. I wanted to see whether stadium location could predict a better or worse home winning percentage. Analyzing the boxplots, we can see that regions don't seem to be a good predictor because all the regions are very similar. The median differences for all regions are within 4.5 and 7, and every box overlaps almost completely, roughly covering the same 3-8 range. This means that since there is little variance between the different regions, it likely isn't a good predictor of the difference in home and away win percentages. When I created a linear model with regions as the predictors, I got a regression line of y = 5.12 + 0.8709N + .6800S + 0.9689W. The R^2 and adjusted R^2 were 0.008238 and -0.1062, respectively, which further proves the point that region isn't a good predictor of the difference. 
<img width="712" height="429" alt="Region_vs_Difference_Boxplots" src="https://github.com/user-attachments/assets/c181e65e-8a82-4ed7-8098-de79249356cd" />
