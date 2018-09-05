# **Opportunity to open new restaurant near Ragsit University, The university in Thailand!**


![coverpage](https://user-images.githubusercontent.com/42993724/45105084-b74aaf00-b15d-11e8-90c2-87ebafee1045.JPG)

### **Introduction Business Problem**
Hello everyone, I'm Chayanant from Thailand. 2 of my friend, Achi and Poom want to know about is it still have an opportunity to open an restaurant around Rangsit University in Thailand. They asked this question to me because I have lived in there for 24 years. There have a lot of demand of restaurant because Rangsit university student almost quite rich because tuition fee quite expensive. I  have seen a lot of them open and close for 24 years. I said a lot, lots of them close. May be only have 40% can survive.



![four](https://user-images.githubusercontent.com/42993724/45105393-57083d00-b15e-11e8-9a67-1999eb08e1d0.JPG)

### **Data**
Foursquare API is suit to this project because first we want to know how many restaurants is already open around the university, what rating that they get and how their far form the university and type of all restaurant.And, Foursquare have all the data that I want.

### **Methodology**
![med](https://user-images.githubusercontent.com/42993724/45106797-d21f2280-b161-11e8-8f57-da072dfc8815.JPG)

To solve the problem, first use Foursquare API to get database of all Thai, Japanese, Chinese and Italian restaurant that around Rangsit University in 2 kilometer (I use this number because almost Rangsit university student almost have a vehicle) in Json type and then change into dataframe by using Pandas. Next, Create the map for visualization by using Folium to see how the competitor are locate near the ragsit university to decide that is already red ocean for each type of restaurant Thai, Japanese, Chinese and Italian. Last, calculate average rating for each type of restaurant, average distance for each type of restaurant and the last thing is how many of them, and plot all of these by using Matplotlib.

![chart3](https://user-images.githubusercontent.com/42993724/45107844-152ec500-b165-11e8-8922-241cd74725f2.JPG)
![result](https://user-images.githubusercontent.com/42993724/45109838-e287cb00-b16a-11e8-8dae-bf3bcb47196f.JPG)
### **Results**
The number of each restaurant is Thai 24, Japanese 18, Italian 2 and Chinese 3.The type of restaurant that already have a lot of competitors is Thai restaurant and Japanese restaurant. For Italian restaurant, Chinese restaurant have just a few Unfortunately the data of rating restaurants around there are not have on Foursquare, maybe it that because Foursquare not popular in Thailand.But, the show must go on. Next, average distance of restaurants for Thai is 995.625000 meters, for Japanese 875.333333 meters, for Chinese 411.333333 meters and for Italian 1240.500000 meters. The Average distance of Italian restaurant is very high.

### **Discussion**
Based on the data that we get in the Results section. Thai restaurant and Japanese restaurant is already have a lot of competitors.So will not going to go to fight with them. And, how could we decide between Chinese and Italian, like I said before the rating restaurants around there are not have on Foursquare, so we will make the decision by look at the average distance of restaurant from Rangsit University. Finally we got it, we should open the new Italian restaurant around Ragsit University.

### **Conclusion**
In Introduction Business Problem, Achi and Poom want to know how many of competitor around the Rangsit University in each type of restaurant Thai, Japanese, Chinese and Italian. After get the data from Foursquare API and clean it, I have plot the location of their competitor to show them. And then, Chose Chinese and Italian restaurant because Thai and Japanese restaurant already have opened a lot (24, 18).Then, we look at the distance of average restaurant of these 2 type and see no Italian restaurant close to the university one is 1116 meters and another one is 1365 meters. So, we chose to open the new Italian restaurant.






