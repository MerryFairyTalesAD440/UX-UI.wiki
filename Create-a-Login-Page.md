Create an OAuth2 client with Google as an identifier. The login is integrated with Google to use as authentication with my web app. This link below goes through the steps of constructing this type of page.

Go to Google’s dev setup site at: [https://console.developers.google.com](https://console.developers.google.com). 
First create a project.

![Create Google Project Img](https://cdn-images-1.medium.com/max/800/1*wOW6GlnLMXfiJRDPo1a-JA.png)

Setup information about your project so that Google can show what types of consent the users gives your app to use information from Google. In my case it is going to be email address and profile picture.

![Consent Screen Img](https://cdn-images-1.medium.com/max/800/1*C2dBhnZjJsmRwzSDiiYnvg.png)

After you have set up the project you need to create a client id for each app (that the user can login with) that you will have for your project. In my case, it is just going to be a web app. I am also adding localhost as authorized origins so that when I test, it will work. When you deploy you need to add the web app URL. Make sure that the "Authorized Javascript origins"have your website URL on the list or the Google sign in button will not allow you access to its API when you press it.

![Client ID Img](https://i.imgur.com/d7uSlmJ.png)

When I push create I get a client id and secret that will be used in my web app to authenticate back to google. (Note: This isn't the same client ID that I use in the code later in this wiki page but in your code, you will use the client ID provided to you)

![id img](https://cdn-images-1.medium.com/max/800/1*MvS8ErH-ggGDFTHeVziSOQ.png)

Simple code to make a simple login page. The top image shows how to put the Google client id in your code and the bottom image shows some code of how to show simple data like the pulled user's email and profile icon.

![client id placement img](https://i.imgur.com/VdSZpeH.png)

![sample code img](https://i.imgur.com/hFUIve6.png)

Run this webapp and click the google login button, and continue your login at google

![google sign in img](https://cdn-images-1.medium.com/max/800/1*Fl2idSbCkguHgNzg0xgJEQ.png)

Proceed with signing in and you should get a result of something resembling the image below.

![Success img](https://cdn-images-1.medium.com/max/800/1*2Q4HglX1mugzvHaOZgYpEA.png)

My Login Page Code link: [https://github.com/MerryFairyTalesAD440/UX-UI/tree/loginpage](https://github.com/MerryFairyTalesAD440/UX-UI/tree/loginpage)

When testing the login page make sure to disable Adblock, enable javascript, and allow cookies because they will stop the Google Oath from working.

Reference link: [https://medium.com/@thomashellstrom/use-google-as-login-in-your-web-app-with-oauth2-352f6c7f10e6](https://medium.com/@thomashellstrom/use-google-as-login-in-your-web-app-with-oauth2-352f6c7f10e6)