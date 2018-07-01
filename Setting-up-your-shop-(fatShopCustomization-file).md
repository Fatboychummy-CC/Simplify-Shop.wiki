[[Return to Setting up your shop|Setting-up-your-shop]]
***
# The fatShopCustomization file:
This is by-far the most painful-to-look at file.  There are a lot of things happening here, and it changes with almost every update.

I will go over each item within, and give a brief explanation on what each does.

***
---------The full shop, for reference.

![Full shop](https://i.imgur.com/tWfKAX0.png)


### `owner`
This simply states who owns the shop.  It is only visible if `showCustomInfo` is set to false.

### `shopName`
This is the name of your shop, displayed at the top of the monitor.

![The name of the shop](https://i.imgur.com/4xl4H0w.png)

### `showCustomInfo`
Setting this to false will cause a placeholder information bar across the bottom to appear, setting it to true will allow you to set up to two lines of information.

![PlaceHolder Shop Description](NULL)
![Custom Shop Description](https://i.imgur.com/N8eLZN4.png)

#### `customInfo`
These only change anything if the above `showCustomInfo` is set to true.  The two strings contained here will be displayed instead of the placeholder.

### `showCustomBigInfo`
Like `showCustomInfo`, setting this to false will cause a placeholder information bar to appear.  If it is true, you can set up to four lines of information.

![PlaceHolder big description](https://i.imgur.com/h3v8Dr9.png)
![Custom big description](NULL)

#### `customBigInfo`
Like `customInfo`, these will only change anything if `showCustomBigInfo` is set to true.  The four strings contained here will be displayed instead of the placeholder.

Note: The word "PUBKEY" will be translated to the shop's public krist address.  This is something you will need to add somewhere, otherwise nobody will know where to send krist to!

### `touchHereForCobbleButton`
Drowning in cobble?
Set this to true and you can have a button on the screen that, when pressed, will eject a stack of cobblestone.

![cobbleButton](https://i.imgur.com/vmyz2uO.png)
