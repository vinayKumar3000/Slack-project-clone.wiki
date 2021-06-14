welcome to the slack-clone
Here there are 4 Main Files
1. For Login Page 
***********************************************
   we Use Firebase as a backend which literally performs everything for us
   Here in our project we use Google authentication which we get from 1. enabling this functionality in Firebase and 2. importing certain functions
   
   a .How we enable this?
   Go to firebase.google.com --> console --> Create Project --> Authentication --> signInMethod --> ( Finally now )Enable Google
   U can also get other signInMethods by enabling those
  
   b .How we get firebase?
   
   npm install -g firebase-tools
   npm install firebase
   
   Now create a firebase.js file 
   As u can see in my firebase.js file 
   1 . I created provider which tells i need GoogleAuthentication
   2 . db which connects with Firestore Data base
   3 . auth which consists a function which we need to use in Login.js( signInWithPopup() )
   u get your firebase configure from firebase.google.com --> console --> Your Project --> project settings --> configure(at bottom)
   add it to ur firebase.js file
   
   Now check my login.js it will make sense



   
