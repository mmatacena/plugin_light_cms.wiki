Managing homepage banner hero or slider without writing HTML.

## Main Features

**Manage Hero Banner (Content Slot 'home-main-m') with**

* Single Image with text over and link to a product or category
* Slider with multiple images with text over and link to a product or category
* Video

![Homepage Top](https://github.com/mmatacena/plugin_light_cms/blob/master/wiki/Homepage_1.png)

**Manage Bottom Banner (Content Slot 'home-product-set-m') with**

* Single Image with text over and link to a product or category

![Homepage Bottom](https://github.com/mmatacena/plugin_light_cms/blob/master/wiki/Homepage_2.png)

The plugin uses _plugin_dis_ to resize the images dinamically.

## How it works

The cartridge will provide the possibility to insert a banner hero or slider without writing any line of HTML. Moreover it will use DIS to resize images. The cartridge adds to the content asset a group of attributes called *Media*.

As per image below, you can see that for defining the hero banner of new Storefront Reference Architecture, you just need to insert some attributes in the new Attributes Group (Media). In the case, we filled **Copy Text** (text over image), **Desktop Image** and the **Component Type** that drives how to render the media and the text. The other two resolution images (if empty) are resized using DIS.

![Content Asset Configuration](https://github.com/mmatacena/plugin_light_cms/blob/master/wiki/Content_Asset_Configuration.png)

The cartridge helps to configure without coding (please note the above Content Asset configuration):

* Hero Banner (home-main-m content slot)
* Bottom Banner (home-product-set-m content slot)

For content slot configuration, two Content Slot templates are provided:

* slots/content/contentMediaBody.isml - used for hero banner (works with Image and Video)
* slots/content/contentSliderBody.isml - used for slider banner

Using the second one (contentSliderBody.isml), you will be able to have a slider that depends how many content assets are in the content slot configuration. For example, using the following configuration:

![Content Slot Configuration - Slider](https://github.com/mmatacena/plugin_light_cms/blob/master/wiki/Content_Slot_Configuration_Slider.png)

You will get three slides:

![Home Slider](https://github.com/mmatacena/plugin_light_cms/blob/master/wiki/Home_Slider.png)

After uploading this cartridge and adding plugin_light_cms to the cartridge path, proceed to:

* [Configuration](https://github.com/mmatacena/plugin_light_cms/wiki/Configuration/)
* [Test](https://github.com/mmatacena/plugin_light_cms/wiki/Test/)