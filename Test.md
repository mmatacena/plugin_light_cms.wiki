Edit the *home-main* Content Asset deleting the html and adding this configuration for each locale. If you want to use DIS for resizing Mobile and Tablet images, you can leave empty. Otherwise, you can set the one you are interested in and they will be used instead of being resized.

![Content Asset Configuration](https://github.com/mmatacena/plugin_light_cms/blob/master/wiki/Content_Asset_Configuration.png)

Configure Content Slot using the new template contentMediaBody.isml.

![Content Slot Configuration - Single Image](https://github.com/mmatacena/plugin_light_cms/blob/master/wiki/Content_Slot_Configuration_Single_Image.png)

Open the Storefront and check if it working.

**All good, the plugin_light_cms is installed and it's working fine!**

## Test DIS

If you have installed the plugin_dis and you want to check if it's working along with plugin_light_cms, you have to set only Desktop Image in the Content Asset configuration.

After that use Chrome Inspect to check that DIS is working. Open the Network tab and resize the screen. If you will see 1-large-h.jpg?sw=896 and 1-large-h.jpg?sw=480, the DIS is working properly and it is resizing the hero image.

![Chrome Inspect](https://github.com/mmatacena/plugin_light_cms/blob/master/wiki/Chrome_Inspect.png)
