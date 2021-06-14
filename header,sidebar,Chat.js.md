header.js
This page doesnot connect with database so this tells how we use flexbox(nothing more)

sidebar
this page connects with Database to get rooms 
a. How we create database firebase.google.com --> console --> your project -->database 
create a collection with rooms and another collection with messages .Manually create few field values

there is a function we can use from firebase to connect and get DB values
1. db.collection("rooms").onSnapShot()
   we get rooms documents and assign it to new state value called channels and add to ur JSX elements to show rooms
   check my code to make more sense .U can also understand how we add rooms from website to Database

Now based on the room value which we click we need to go that chat page
for this we use Routers

As we get room ids from Database we pass it to Chat.js through routers 
routers logic can be understood from App.js file


Flow 
SideBar(connects to DB and get room ids and values)
when we click on Siderbar Options(get its room id and use history.push for routing) ---> App.js (check for room id)--> render Chat.js
Check my sidebar.js and sidebarOption.js to make more sense


Chat.js

access the room id and connect to Database
Now get messages based on roomId and render those
U can also add messages to Database 
Check My Chat.js and ChatInput.js to make more sense  




How we track user object? which we get after login 
Use either hooks or local.storage 
1. to get more idea on hooks 
watch useEffect,useReducer,useContext,usestate from web dev simplified
it will take around 50 min to complete 4 videos and check my code to make more sense
 
otherwise
2. local.setItem('user',user);

Thats it