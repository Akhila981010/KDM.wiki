Welcome to the KDM wiki!
****In class programming Assignment 1****

Student id : 16322891 – Akhila Thotapalli
Student id : 16330050 – Bhargav Santosh Areti

Description:
The nltk (natural language tool kit) sentiment analysis and the  data visualization tasks are performed to find the frequency distribution of the data using python pandas library.
Objective:
The main objective of the Icp is to find the frequency distribution and performing data visualization tasks on the given data.
Implementation:
Our design /Implementations include to perform visualizations such as 
Data visualization using word cloud. 

Source code:

from collections import Counter
dictionary=Counter(fdist)
import matplotlib.pyplot as plt
from wordcloud import WordCloud
 
cloud=WordCloud(max_font_size=70,colormap="hsv").generate_from_frequencies(dictionary)
plt.figure(figsize=(15,5))
plt.imshow(cloud, interpolation='bilinear')
plt.axis('off')
plt.show()
 
output:
https://drive.google.com/file/d/1wP1O76JiG-D6XYe-CuJS1UoZpcfoXmBf/view?usp=sharing

Frequency distribution of first 10 common words using pie chart :

source code:
words=['.','on','can',':','[','s','and','peoples','a','understand']
count=[5,4,4,2,2,2,2,2,2,2]
fig=plt.figure(figsize=(10,7))
plt.pie(count,labels=words)
plt.show()

output: https://drive.google.com/file/d/16YEFgCecKJfvhXb1C97JcauA2Hs5MO96/view?usp=sharing

Data visuzalization of first 10 common words using bar graph:
Source code:

words=['.','on','can',':','[','s','and','peoples','a','understand']
count=[5,4,4,2,2,2,2,2,2,2]
# plt.bar(words,count,color=['red','blue','orange','green'])
plt.bar(words,count)
plt.show()

Output:https://drive.google.com/file/d/1aVEyuUx2_XYXiJVrx0E-KnkWawGhzzws/view?usp=sharing

Conclucions:
Using google colab  notebook the data is read using padas library  and three data analysis task are performed  such. As visualization one with word cloud, another with pie chart lastly with a bar chart  for the given data set. 
The challenges we have faced :
The challenges we have face while performing the frequency distribution of first 10 words for pie chart . First we have decided to perform the frequency distribution for all the 56 words  but, we only mentioned the words and the count. As we have less time we didn’t able to trace the errors while performing fdist for all words in the paragraph.

Video link:
https://youtu.be/bt3wiTOD_3c