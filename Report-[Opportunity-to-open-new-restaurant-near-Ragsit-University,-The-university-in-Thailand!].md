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



