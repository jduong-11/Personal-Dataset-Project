## Motivation
I've played baseball my whole life. My earliest memories of baseball aren't of playing baseball, but of going to Oakland Coliseum to watch my hometown team play another close game against the SF Giants. These memories have led me to ask: Why do some teams seem to win more at home than away, and what factors, such as elevation, region, and fan environment, might help predict which teams have a stronger advantage at home? To answer this, I examined MLB home and away records from the last 5 seasons and measured each team's home-field advantage as the difference between its home and away win percentages. I then tested whether a stadium's region, elevation, and fanbase toxicity could predict the size of that advantage. 

## Data Processing
To get the MLB home and away records, I used TeamRankings, which gave me this data from the last 5 years. I got the stadiums' elevation and average temperatures from Baseball Savant's Statcast Park Factor leaderboard for the last 5 years. To measure fan environment, I used Bleacher Report's 2018 ranking of MLB's most toxic fanbases. Finally, I assigned each team to a geographic region (East, North, South, or West) myself. 
I copied all the information from  the websites onto an Excel sheet and then downloaded the CSV file. I then uploaded the CSV file to R so that I could create visualizations and analyze the data. When cleaning the data, I realized that 2 teams switched stadiums(Oakland/Sacramento Athletics & Tampa Bay Rays). With these teams, I just averaged the elevations of the 2 stadiums. 


## Analysis
The visualizations below show the number of teams that had a higher win percentage at home versus away and the 5-number summary(including mean) of the difference column. Of the 30 MLB teams, 28 had a better home record than away, which suggests a home-team advantage. Looking at the 5-number summary, the middle 50% of the teams had between 3.5% and 8.35% more home wins than away wins. There were 2 teams, though, Houston and Washington, that had more away wins than home wins. 

<img width="678" height="395" alt="Home_Team_Advantage_graph" src="https://github.com/user-attachments/assets/dc75d84b-701f-4843-9ba8-7aca0cfa9e74" />
<img width="355" height="50" alt="Difference_5_number_summary" src="https://github.com/user-attachments/assets/3ccf1ce9-b936-4227-8578-ecff1dcc6366" />

Now, looking at how location affects home wins, the visualizations below show the boxplot distribution of the difference in home vs. away win percentage by stadium location. I wanted to see whether stadium location could predict a better or worse home winning percentage. Analyzing the boxplots, we can see that regions don't seem to be a good predictor because all the regions are very similar. The median differences for all regions are within 4.5 and 7, and every box overlaps almost completely, roughly covering the same 3-8 range. This means that since there is little variance between the different regions, it likely isn't a good predictor of the difference in home and away win percentages. When I created a linear model with regions as the predictors, I got a regression line of y = 5.12 + 0.8709N + .6800S + 0.9689W. The R² and adjusted R² were 0.008238 and -0.1062, respectively, which further proves the point that region isn't a good predictor of the difference.

<img width="712" height="429" alt="Region_vs_Difference_Boxplots" src="https://github.com/user-attachments/assets/c181e65e-8a82-4ed7-8098-de79249356cd" />
<img width="460" height="316" alt="Screenshot 2026-11-30 at 3 45 10 PM" src="https://github.com/user-attachments/assets/d60eec91-c2c3-47ae-a3ae-4716eb919dcc" />

The next two graphs show the linear relationship between home-field advantage (home win % - away win %) and two stadium characteristics: average game-time temperature and elevation. Both graphs seem pretty random and don't have a strong correlation. The regression line for temperature is nearly flat (slope ≈ −0.07), and temperature explains less than 1% of the variation in home-field advantage (R² = 0.004). Elevation shows a very slightly positive relationship with home-field advantage, with elevation explaining around 20% of the variation in home-field advantage(slope ≈ 0.0017, R² = 0.19). However, the results are skewed by Colorado's Coors Field, which sits at an elevation of around 5000 and has the league's highest home-field advantage at 13.8%. If we removed this data point, the relation disappears(R² = 0.03). Temperature and Elevation don't seem to be good predictors of home-field advantage. However, for elevation, Coors Field is a unique case: the thin air at such a high elevation causes the balls to move less and fly farther, which may give the Rockies an advantage of being more used to this movement. But with only one high-elevation stadium, we can't generalize these findings to show that elevation has an effect on home-field win percentage. 

<img width="722" height="433" alt="Screenshot 2026-12-02 at 1 05 51 PM" src="https://github.com/user-attachments/assets/9a9e3fdd-92f7-45c7-bf7f-059d3841473d" />
<img width="718" height="434" alt="Screenshot 2026-12-02 at 1 05 37 PM" src="https://github.com/user-attachments/assets/4aa53ca1-ec80-4794-a8e6-4e3d3bf8a333" />

Finally, below is the difference vs. fanbase toxicity graph. The slope is slightly negative (-0.06), which would suggest that a more toxic fanbase would have a slightly larger home-field advantage. However, toxicity only explains around 2% of the variation, and the data points, again, seem to be very random. The direction does match the idea that a hostile crowd would help the home team, but the data doesn't support it. It's also worth noting that this toxicity ranking is from 2018, and it doesn't reflect the fanbase over the 5-year window from 2021-2026. 

<img width="714" height="435" alt="Difference_vs_Toxicity_graph" src="https://github.com/user-attachments/assets/a8d388b9-32af-4393-a898-bf83e6602ed6" />

## Conclusion

Overall, the data from the last 5 years does show that home-field advantage is a thing; however, region, elevation, temperature, and fanbase toxicity are not very good predictors of a home-field advantage. 
