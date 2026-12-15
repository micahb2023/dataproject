# How Social Media Affects Well-Being

**Team Members:** Jianru Lyu, Micah Boyer

## Contents

- Introduction
- Dataset
- Methodology
- Results and Discussion
- Challenges and limitations
- Reference


## Introduction
Social media is part of daily life for people of different ages. Understanding how social media habits relate to well-being is important because people use these platforms while also managing sleep, work or school, and other daily activities. Sleep is an important part of well-being: [the Centers for Disease Control and Prevention](https://www.cdc.gov/sleep/about/index.html) explains that healthy sleep supports emotional well-being, mood, attention, and memory. [A recent review](https://www.sciencedirect.com/science/article/pii/S0165032724014265) also found connections among social media use, sleep, and mental health in young people.

In this project, we examine how social media use and screen time are associated with sleep and well-being. We compare mental health scores and reported overall impact of social media among students with different levels of social media use or sleep duration. We also examine how screen time is related to sleep quality, stress, and happiness, and how sleep quality is related to stress and happiness. Our goal is to identify patterns among these measures and better understand how social media habits and sleep are connected to well-being. 

## Dataset
Our project uses two datasets from Kaggle to explore the relationship between social media use and mental health. Together, they include information about social media habits, sleep, stress, happiness, and mental health. We downloaded the datasets as CSV files and analyzed them with Python.
- [Impact of Social Media on Health](https://www.kaggle.com/datasets/sumeakash/impact-of-social-media-on-health/data) : This dataset includes 1,705 student records. It contains information about average daily social media use, sleep hours, mental health scores, and the reported Overall_Impact of social media. It also includes demographic information such as age, gender, academic level, and country. We use this dataset to compare mental health and reported social media impact across usage and sleep groups.
- [Mental Health and Social Media Balance](https://www.kaggle.com/datasets/prince7489/mental-health-and-social-media-balance-dataset ): This dataset includes 500 records about social media habits and well-being. Its variables include daily screen time, sleep quality, stress level, happiness index, exercise frequency, and days without social media. We use it to examine how screen time relates to sleep quality, stress, and happiness, and how sleep quality relates to stress and happiness.

The datasets were analyzed separately because they contain different variables and do not provide a shared identifier for matching individual participants. Their results are therefore discussed as findings from two separate datasets.

## Methodology
We analyzed the two Kaggle datasets separately because they contain different variables and represent different participant groups. We used Python libraries, including Pandas, NumPy, and Matplotlib, to organize, summarize, and visualize the data. Before analysis, we checked both datasets for missing values and exact duplicate rows. Our initial checks found no missing values or exact duplicate rows.

For the Impact of Social Media on Health dataset, we examined the relationship between sleep duration and mental health scores. We calculated the correlation coefficient with Pandas and used a scatter plot with a linear regression line to visualize the relationship. We also created a box plot to compare sleep-duration distributions across the Negative, Neutral, and Positive Overall_Impact categories.

For the Mental Health and Social Media Balance dataset, we calculated correlation coefficients to examine the relationships between daily screen time and sleep quality, stress, and happiness. We also examined the relationships between sleep quality, stress, and happiness. Scatter plots and linear regression lines were used to display these relationships.

We interpreted correlation coefficients as measures of association. A positive coefficient indicates that two variables tend to increase together, while a negative coefficient indicates that one tends to decrease as the other increases. 

## Results and Discussion

In figures 1 and 2, we look at the relationship between screen time, stress, and overall happiness. The plot shows a strong positive correlation for screen time and stress, with the **$r$** value being 0.73. The other plot between screen time and happiness shows a strong negative correlation, with the **$r$** value being -0.7. This shows that there is a strong relationship between sleep time, stress, and screen time. 

<p align="center">
  <img src="presentation/Screen_Time_with_Stress_and_Happiness.png" width="500">
</p>
<p align="center"><strong>Figure 1,2: Relationships between screen time, stress, and happiness</strong></p>

Figure 3 shows a downward trend between daily screen time and sleep quality. People with longer screen time generally reported lower sleep quality scores. Figure 4 shows that students with high academic confidence had an average screen time of about 5.8 hours per day, compared with 4.1 hours for students with low academic confidence.

Overall, longer daily screen time was associated with lower sleep quality but higher academic confidence. The academic confidence result does not support our original hypothesis of a negative relationship between screen time and academic performance.

<p align="center">
  <img src="presentation/Screen_Time_In_Relation_To_Sleep_Quality_And_Academic_Confidence.png" width="500">
</p>

<p align="center"><strong>Figure 3,4:Screen time in relation to Sleep Quality and Academic Confidence</strong></p>


Figure 5 shows the relationship between sleep quality and stress levels. The downward trend indicates that people with higher sleep quality scores generally have lower stress levels. The correlation coefficient of −0.585 shows a moderate negative relationship. Although stress levels vary among people with similar sleep quality scores, the overall pattern shows that better sleep quality is associated with lower stress.

<p align="center">
  <img src="presentation/Sleep_Quality_and_Stress.png" width="500">
</p>
<p align="center"><strong>Figure 5: Relationship between sleep quality and stress</strong></p>

Figure 6 shows the relationship between sleep quality and happiness. The upward trend indicates that people with higher sleep quality scores generally report higher happiness scores. The correlation coefficient of 0.679 shows a moderately strong positive relationship.

Overall, these findings support our hypothesis that higher sleep quality is associated with lower stress and greater happiness. The results suggest that sleep quality is an important factor to consider when examining mental well-being.

<p align="center">
  <img src="presentation/Slee_Quality_And_Happiness.png" width="500">
</p>
<p align="center"><strong>Figure 6: Relationship between sleep quality and happiness</strong></p>

Figure 6 shows a strong positive relationship between sleep duration and mental health scores (r = 0.78537). Students who reported more hours of sleep generally also reported higher mental health scores. Figure 7 shows a similar pattern across the Overall_Impact categories: the median sleep duration is lowest in the Negative group, higher in the Neutral group, and highest in the Positive group. Together, these plots show that longer sleep is associated with higher mental health scores and more positive reported Overall_Impact in this dataset.

<p align="center">
  <img src="presentation/Sleep_Duration_and_Mental_Health_Score.png" width="500">
</p>
<p align="center"><strong>Figure 7: Sleep duration and mental health scores</strong></p>

<p align="center">
  <img src="presentation/Sleep_Duration_by_Overall_Impact.png" width="500">
</p>
<p align="center"><strong>Figure 8: Sleep duration by Overall Impact</strong></p>



## Challenges and limitations
Our project had several challenges and limitations:
- Different datasets and measures: The two datasets describe different groups of people and use different measures. For example, one includes average daily social media use and sleep duration, while the other includes screen time and sleep quality. We analyzed them separately because they could not be combined into one consistent dataset. This also means that results from the two datasets should not be compared as if they came from the same group of people.
- Self-reported measures: The datasets include reported scores for sleep quality, stress, happiness, and mental health. These scores describe participants’ reported experiences, but they are not clinical diagnoses or objective measurements. Responses may also differ in how participants understand or use the rating scales.
- Correlation does not show causation: Our analysis found relationships between several measures, such as screen time and sleep quality, and sleep duration and mental health scores. However, correlation cannot show that one factor caused another. Other factors that we did not analyze may be related to both social media habits and well-being.
- Measures of screen time may differ: Daily screen time and average daily social media use are not necessarily the same measure. Screen time may include activities beyond social media, depending on how the question was defined. Therefore, findings from these two measures should be interpreted separately.

## Conclusion and future work
Our results show that screen time and sleep are associated with several aspects of mental well-being. Longer daily screen time was related to higher stress, lower happiness, and lower sleep quality. Higher sleep quality was also associated with lower stress and greater happiness. In the student dataset, sleep duration had a strong positive correlation with mental health scores. Students in the positive overall impact group also tended to report longer sleep than those in the Negative group.

As social media continues to play a larger role in daily life, future studies could examine how different types of social media use, such as messaging, watching videos, and scrolling through posts, relate to well-being. Researchers could also track people over time to better understand how changes in screen time relate to changes in sleep and stress. These findings could help develop media literacy programs that teach people to recognize unhealthy screen habits and make informed decisions about their social media use.

## Reference
- How Much Sleep Do You Really Need? - National Sleep Foundation: 
https://www.thensf.org/how-many-hours-of-sleep-do-you-really-need/
- About Sleep - Centers for Disease Control and Prevention (2024): [https://www.cdc.gov/sleep/about/](https://www.cdc.gov/sleep/about/)
- Social Media Use, Mental Health and Sleep: A Systematic Review with Meta-Analyses - Ahmed et al. (2024): [https://doi.org/10.1016/j.jad.2024.08.193](https://doi.org/10.1016/j.jad.2024.08.193)
- Impact of Social Media on Health - Kaggle: [https://www.kaggle.com/datasets/sumeakash/impact-of-social-media-on-health](https://www.kaggle.com/datasets/sumeakash/impact-of-social-media-on-health)
- Mental Health and Social Media Balance Dataset - Kaggle: [https://www.kaggle.com/datasets/prince7489/mental-health-and-social-media-balance-dataset](https://www.kaggle.com/datasets/prince7489/mental-health-and-social-media-balance-dataset)
