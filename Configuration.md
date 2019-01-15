## System Objects Configuration

Import metadata configuration (metadata/plugin_light_cms_system_object.xml)

## Content Asset Configuration

![Content Asset Configuration](https://github.com/mmatacena/plugin_light_cms/blob/master/wiki/Content_Asset_Configuration.png)

**Component Type**: how the image/video will be rendered. Three type have been implemented:

* content/homepageHero.isml
    * Used for homepage Hero image
* content/homepageVideo.isml
    * Used for homepage Hero video
* content/homepageBottom.isml
    * Used for homepage bottom image (Shop the Style)

**Copy Text**: Text used along with image. In the case implemented, it is text over image.

**Mobile Image (Optional)**: Image you want for mobile devices. _If not defined, DIS will render dinamically starting from Desktop Image._

**Tablet Image (Optional)**: Image you want for tablet devices. _If not defined, DIS will render dinamically starting from Desktop Image._

**Desktop Image**: Image you want for desktop devices.

**Alt Image (not yet implemented)**: it can be useful for SEO purpose.

**Product Link**: Product ID you want to link to the Image.

**Category Link**: Category ID you want to link to the Image. If it set along with Product Link, the image will have the link to Product.

**Video ID**:

* Youtube: https://www.youtube.com/watch?v=y0XW0qVkCMg > Video ID is y0XW0qVkCMg
* Vimeo: https://vimeo.com/86033998 > Video ID is 86033998

**Video Service**: YouTube and Vimeo have been implemented.
