rtSocial is the lightest, yet smartest WordPress plugin for sharing your content on social media!

Download plugin from WordPress plugin directory (https://wordpress.org/plugins/rtsocial/). 
Install and activate it your WordPress dashboard like other plugins. 

You can find the settings of rtSocial plugin under Settings -> rtSocial Options. Choose required options as per the need. 

![rtsocial-admin-setting-screen](https://user-images.githubusercontent.com/7771963/29602997-0a207ac6-8800-11e7-885c-f79448354653.png)

### rtSocial settings
  
  * Placement Settings - This setting will help you to set where you want the social-media sharing buttons to appear. 

  * Button Style - Using this option you can specify your favorite button style.

  * Alignment Settings - This will set a default alignment for the buttons.

  * Your Google API key - If you want to keep the Google + icon active then you will have to generate and paste your google API key here. 
Here is the required documentation for the google API key - https://developers.google.com/+/web/api/rest/oauth

  * Active Buttons - This is the active set of social-media sharing buttons. Drag buttons around to reorder them OR drop them into the _Inactive_ list to disable them. All buttons cannot be disabled!

  * Inactive Buttons - This is the inactive set of social-media sharing buttons. Drop buttons back to the _Active_ list to re-enable them.

  * Hide counts - You can mark this checked if you do not wish to show the counts.

  * Twitter Button Settings - Using this option you can specify your Twitter handle.

  * Facebook Button Settings - Using this option you can specify a button style for the Facebook button.

### How does it work?

  * Unlike other social sharing plugins, rtSocial does not use iframes instead it uses non-blocking JavaScript.

  * It uses a single sprite with all required images, hence eliminates the need to load images from the service provider’s CDN.

  * It's compatible with all WordPress Themes.

### How to get Facebook Access Token
Facebook APP access token is a string that is used to identify applications and can be applied by the application to make graph API calls. Getting a token for Facebook app is absolutely free. All you need to do here is open Graph API Explorer and follow these easy steps:

1. Go to Facebook Developer account: https://developers.facebook.com/apps
![Picture 1](https://user-images.githubusercontent.com/5962216/156354970-998d485a-10c1-4f46-ac36-a648ac3787d4.png)

2. Press Create App
3. Select a suitable app category as per your need. For example, we are selecting None here. And press Next
![Picture 2](https://user-images.githubusercontent.com/5962216/156355231-6690d9d7-56a6-405b-a90c-6e03706c7461.png)

4. Add app name and email address and press Create app button.
![Picture 3](https://user-images.githubusercontent.com/5962216/156355317-899b11a4-de95-48c0-82e0-d6ee7ded4771.png)

5. Go to https://developers.facebook.com/tools/explorer and replace Graph API Explorer with the app you’ve created and select App Token option from the User or Page dropdown box as shown in the following screenshot.
![Picture 4](https://user-images.githubusercontent.com/5962216/156355505-8fc0ba16-a74b-4336-9c7b-7e6a8fde5636.png)


Once this is done, you will get the App Access Token.
