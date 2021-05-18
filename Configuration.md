## <a name="table-of-contents"></a>Table of Contents

* [How customize style](#how-customize-style)

* [General options](#general-options)
    - [Presets](#presets)
    - [Bgr image](#bgr-image)
    - [Dark style](#dark-style)
    - [Separate contacts](#separate-contacts)
    - [Reduce contacts](#reduce-contacts)
    - [Hide contacts separate lines](#hide-contacts-separate-lines)

* [Dimensions options](#dimensions-options)
    - [Height offset - chat](#hide-offset-chat)
    - [Height offset - contacts](#hide-offset-contacts)
    - [Width - chat](#width-chat)
    - [Width - contacts](#width-contacts)
    - [Corner smooth - chat](#corner-smooth-chat)
    - [Corner smooth - contacts](#corner-smooth-contacts)
    - [Blur intensity - chat](#blur-intensity-chat)
    - [Blur intensity - contacts](#blur-intensity-contacts)

* [Colour options](#colour-options)
    - [Bgr colour - chat](#bgr-colour-chat)
    - [Bgr colour - contacts](#bgr-colour-contacts)
    - [Header colour - chat](#header-colour-chat)
    - [Header colour - contacts](#header-colour-contacts)
    - [Selected contact - bgr](#selected-contact-bgr)
    - [Selected contact - mark](#selected-contact-mark)
    - [Message bgr - your](#message-bgr-your)
    - [Message bgr - guest](#message-bgr-guest)
    - [Text colour](#text-colour)
    - [Link colour](#link-colour)
    - [Notice colour](#notice-colour)
    - [Read marker colour](#read-marker-colour)
    - [Input field bgr](#unput-field-bgr)
    - [Input field text colour](#input-field-text-colour)

* [Presets settings](#presets-settings)
    - [Default](#preset-default)
    - [Spring](#preset-spring)
    - [Summer](#preset-summer)
    - [Winter](#preset-winter)
    - [Dream](#preset-dream)
    - [Office](#preset-office)

* [Additional backgrounds](#additional-backgrounds)

<br>

***

## <a name="how-customize-style"></a>How customize style

1. Click on the Stylus extension icon.
2. Make sure a checkbox is checked.
3. Click on the configure icon. It will show the customize style window with 28 customizable options.

![configure](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-style-select-dialog.png)

<br>

***

## <a name="general-options"></a>General options
This section refers to settings that change general the app appearance.


### <a name="presets"></a>Presets
Allow select one of 7 presets.

Item              | Description
----------------- | -----------------
Default value     | `Default`
Available values  | `Default`, `Spring`, `Summer`, `Winter`, `Autumn`, `Dream`, `Office`
***Notice:***     | Only the `Default` preset is fully configurable. <br>Other presets overwrite some options and change their value has **no visual effect**. <br>If you want full control of the theme - select the `Default` preset and configure it as you want. <br/> To see the option's value of other presets go to a [presets settings](#presets-settings) section.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-presets.gif)


### <a name="bgr-image"></a>Bgr image
Allow set a background image.

Item              | Description
----------------- | -----------------
Default value     | `null`
Available values  | image URL wrapped **single** `'` or double `"`  quotes
Examples          | `"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/city.jpg"`

See also [additional background](#additional-backgrounds) section;


### <a name="dark-style"></a>Dark style
Turn dark style - change the emoji, the quick emoji and the reference person windows background colour.

Item              | Description
----------------- | -----------------
Default value     | `OFF`
Available values  | `OFF`, `ON`
***Notice:***     | To keep colour consistency use this option together with the WhatsApp native dark mode.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-dark-style.gif)


### <a name="separate-contacts"></a>Separate contacts
Change layout by separate the contact list and move it to the left.

Item              | Description
----------------- | -----------------
Default value     | `OFF`
Available values  | `OFF`, `ON`
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-separate-contact.gif)


### <a name="reduce-contacts"></a>Reduce contacts
Resize avatar and hide last message preview and date.   

Item              | Description
----------------- | -----------------
Default value     | `OFF`
Available values  | `OFF`, `ON`
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-reduce-contacts.gif)


### <a name="hide-contacts-separate-lines"></a>Hide contacts separate lines
Hide separate lines between contact items.

Item              | Description
----------------- | -----------------
Default value     | `OFF`
Available values  | `OFF`, `ON`
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-hide-contacts-separate-line.gif)

<br>

***

## <a name="dimensions-options"></a>Dimensions options
This section refers to settings that change the sizing of the app elements.


### <a name="hide-offset-chat"></a>Height offset - chat
Defines top and bottom margin of the chat window. 

Item              | Description
----------------- | -----------------
Default value     | `32px`
Available values  | `4px` -  `128px`
***Notice:***     | This option works only when the [separate contacts](#separate-contacts) option is ON 
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-height-offset-chat.gif)


### <a name="hide-offset-contacts"></a>Height offset - contacts
Defines top and bottom margin of the contact list window.

Item              | Description
----------------- | -----------------
Default value     | `0px`
Available values  | `0px` -  `128px`
***Notice:***     | This option works only when the [separate contacts](#separate-contacts) option is ON
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-height-offset-contacts.gif)


### <a name="width-chat"></a>Width - chat
Defines width of the chat window.

Item              | Description
----------------- | -----------------
Default value     | `1000px`
Available values  | `480px` -  `2280px`
***Notice:***     | If screen width is lower than 2280px it will be resized until reach screen width. 
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-width-chat.gif)


### <a name="width-contacts"></a>Width - contact
Defines width of the contact list window.

Item              | Description
----------------- | -----------------
Default value     | `360px`
Available values  | `240px` -  `500px`
***Notice:***     | If screen width is lower than 2280px it will be resized until reach screen width.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-width-contacts.gif)


### <a name="corner-smooth-chat"></a>Corner smooth - chat
Defines border radius of the chat window.

Item              | Description
----------------- | -----------------
Default value     | `16px`
Available values  | `1px` -  `48px`
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-corner-smooth-chat.gif)


### <a name="corner-smooth-contacts"></a>Corner smooth - contacts
Defines top-right and bottom-right border radius of the contact list window.

Item              | Description
----------------- | -----------------
Default value     | `0px`
Available values  | `0px` -  `48px`
***Notice:***     | This option works only when the [separate contacts](#separate-contacts) option is ON
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-corner-smooth-contacts.gif)


### <a name="blur-intensity-chat"></a>Blur intensity - chat
Defines blur intensity of the chat window.

Item              | Description
----------------- | -----------------
Default value     | `16px`
Available values  | `1px` -  `64px`
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-blur-intensity-chat.gif)


### <a name="blur-intensity-contacts"></a>Blur intensity - contacts
Defines blur intensity of the contact list window.

Item              | Description
----------------- | -----------------
Default value     | `16px`
Available values  | `1px` -  `64px`
***Notice:***     | This option works only when the [separate contacts](#separate-contacts) option is ON
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-blur-intensity-contacts.gif)

<br>

***

## <a name="colour-options"></a>Colour options
This section refers to settings that change the colours of the app elements.

### <a name="bgr-colour-chat"></a>Bgr colour - chat
Defines background colour of the chat window.

Item              | Description
----------------- | -----------------
Default value     | `rgba(0, 0, 0, 0.2)`
Available values  | any colour in `rgba`, `hsla` or `hex` format.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-bgr-colour-chat.gif)


### <a name="bgr-colour-contacts"></a>Bgr colour - contacts
Defines background colour of the contact list window.

Item              | Description
----------------- | -----------------
Default value     | `rgba(0, 0, 0, 0.2)`
Available values  | any colour in `rgba`, `hsla` or `hex` format.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-bgr-colour-contacts.gif)


### <a name="header-colour-chat"></a>Header colour - chat
Defines header colour of the chat window.

Item              | Description
----------------- | -----------------
Default value     | `rgba(0, 0, 0, 0.2)`
Available values  | any colour in `rgba`, `hsla` or `hex` format.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-header-colour-chat.gif)


### <a name="header-colour-contacts"></a>Header colour - contacts
Defines header colour of the contact list window.

Item              | Description
----------------- | -----------------
Default value     | `rgba(0, 0, 0, 0.2)`
Available values  | any colour in `rgba`, `hsla` or `hex` format.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-header-colour-contacts.gif)


### <a name="selected-contact-bgr"></a>Selected contact - bgr
Defines background colour of the selected contact list item.

Item              | Description
----------------- | -----------------
Default value     | `rgba(0, 0, 0, 0.2)`
Available values  | any colour in `rgba`, `hsla` or `hex` format.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-selected-contact-bgr.gif)


### <a name="selected-contact-mark"></a>Selected contact - mark
Defines left border colour of the selected contact list item.

Item              | Description
----------------- | -----------------
Default value     | `#65bfff`
Available values  | any colour in `rgba`, `hsla` or `hex` format.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-selected-contact-mark.gif)


### <a name="message-bgr-your"></a>Message bgr - you
Defines background colour of the messages sent by you.

Item              | Description
----------------- | -----------------
Default value     | `#0e3d55`
Available values  | any colour in `rgba`, `hsla` or `hex` format.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-message-bgr-you.gif)


### <a name="message-bgr-guest"></a>Message bgr - guest
Defines background colour of the messages received from others.

Item              | Description
----------------- | -----------------
Default value     | `#262d31`
Available values  | any colour in `rgba`, `hsla` or `hex` format.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-message-bgr-guest.gif)


### <a name="text-colour"></a>Text colour
Defines text colour of the app.

Item              | Description
----------------- | -----------------
Default value     | `#ffffff`
Available values  | any colour in `rgba`, `hsla` or `hex` format.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-txt-colour.gif)


### <a name="link-colour"></a>Link colour
Define links colour of the app.

Item              | Description
----------------- | -----------------
Default value     | `#68bbe4`
Available values  | any colour in `rgba`, `hsla` or `hex` format.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-link-colour.gif)


### <a name="notice-colour"></a>Notice colour
Defines background colour of the message notification circle.

Item              | Description
----------------- | -----------------
Default value     | `#65bfff`
Available values  | any colour in `rgba`, `hsla` or `hex` format.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-notice-colour.gif)


### <a name="read-marker-colour"></a>Read marker colour
Define colour of the read message marker.

Item              | Description
----------------- | -----------------
Default value     | `#65bfff`
Available values  | any colour in `rgba`, `hsla` or `hex` format.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-read-marker-colour.gif)



### <a name="unput-field-bgr"></a>Input field bgr
Define background colour of the search input and message input.

Item              | Description
----------------- | -----------------
Default value     | `rgba(0,0,0,0.2)`
Available values  | any colour in `rgba`, `hsla` or `hex` format.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-input-field-bgr.gif)


### <a name="input-field-text-colour"></a>Input field text colour
Define text colour of the search input and message input.

Item              | Description
----------------- | -----------------
Default value     | `rgba(255,255,255, 0.9)`
Available values  | any colour in `rgba`, `hsla` or `hex` format.
Preview           | ![presets](https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/doc/doc-input-field-txt.gif)

<br>

***

## <a name="presets-settings"></a>Presets settings
This section describes the app presets configuration.  


### <a name="preset-default"></a>Default
This preset is **fully** configurable and should be used if you want to create your own theme.


### <a name="preset-spring"></a>Spring
If this preset is select only 
`Dark style`, 
`Height offset - chat`, 
`Height offset - contacts`, 
`Width - chat`, 
`Width - contacts`, 
`Corner smooth - chat`, 
`Corner smooth - contacts`,
`Blur intensity - chat`,
`Blur intensity - contacts`
option can be changed. 

Other options are overwritten by these values:

Option                        | Value
----------------------------- | -----------------
Bgr image                     | `'https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/spring.jpg'`
Separate contacts             | `ON`
Reduce contacts               | `ON`
Hide contacts separate lines  | `OFF`
Bgr colour - chat             | `rgba(0, 0, 0, 0.3)`
Bgr colour - contacts         | `rgba(0, 0, 0, 0.3)`
Header colour - chat          | `rgba(0, 0, 0, 0.3)`
Header colour - contacts      | `rgba(0, 0, 0, 0.3)`
Selected contact - bgr        | `rgba(0, 0, 0, 0.2)`
Selected contact - mark       | `#78b30f`
Message bgr - you             | `#181818`
Message bgr - guest           | `#222`
Text colour                   | `#fff`
Link colour                   | `#70ddcb`
Notice colour                 | `#aeea58`
Read marker colour            | `#97e113`
Input field bgr               | `rgba(0, 0, 0, 0.2)`
Input field text colour       | `#fff`


### <a name="preset-summer"></a>Summer
If this preset is select only
`Dark style`,
`Height offset - chat`,
`Height offset - contacts`,
`Width - chat`,
`Width - contacts`,
`Corner smooth - chat`,
`Corner smooth - contacts`,
`Blur intensity - chat`,
`Blur intensity - contacts`
option can be changed.

Other options are overwritten by these values:

Option                        | Value
----------------------------- | -----------------
Bgr image                     | `'https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/summer.jpg'`
Separate contacts             | `ON`
Reduce contacts               | `ON`
Hide contacts separate lines  | `ON`
Bgr colour - chat             | `rgba(0, 0, 0, 0.3)`
Bgr colour - contacts         | `rgba(0, 0, 0, 0.3)`
Header colour - chat          | `rgba(0, 0, 0, 0.3)`
Header colour - contacts      | `rgba(0, 0, 0, 0.3)`
Selected contact - bgr        | `rgba(0, 0, 0, 0.2)`
Selected contact - mark       | `#fcd7a4`
Message bgr - you             | `#180E18`
Message bgr - guest           | `#261D3C`
Text colour                   | `#fff`
Link colour                   | `#E5B19C`
Notice colour                 | `#c381ff`
Read marker colour            | `#c381ff`
Input field bgr               | `rgba(0, 0, 0, 0.2)`
Input field text colour       | `#fff`


### <a name="preset-autumn"></a>Autumn
If this preset is select only
`Dark style`,
`Height offset - chat`,
`Height offset - contacts`,
`Width - chat`,
`Width - contacts`,
`Corner smooth - chat`,
`Corner smooth - contacts`,
`Blur intensity - chat`,
`Blur intensity - contacts`
option can be changed.

Other options are overwritten by these values:

Option                        | Value
----------------------------- | -----------------
Bgr image                     | `'https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/autumn.jpg'`
Separate contacts             | `OFF`
Reduce contacts               | `ON`
Hide contacts separate lines  | `ON`
Bgr colour - chat             | `rgba(0, 0, 0, 0.3)`
Bgr colour - contacts         | `rgba(0, 0, 0, 0.3)`
Header colour - chat          | `rgba(0, 0, 0, 0.3)`
Header colour - contacts      | `rgba(0, 0, 0, 0.3)`
Selected contact - bgr        | `rgba(0, 0, 0, 0.2)`
Selected contact - mark       | `#c63834`
Message bgr - you             | `#2f2c2c`
Message bgr - guest           | `#2b2a2a`
Text colour                   | `#fff`
Link colour                   | `#e8716e`
Notice colour                 | `#f7c673`
Read marker colour            | `#f7c673`
Input field bgr               | `rgba(0, 0, 0, 0.2)`
Input field text colour       | `#fff`


### <a name="preset-winter"></a>Winter
If this preset is select only
`Dark style`,
`Height offset - chat`,
`Height offset - contacts`,
`Width - chat`,
`Width - contacts`,
`Corner smooth - chat`,
`Corner smooth - contacts`,
`Blur intensity - chat`,
`Blur intensity - contacts`
option can be changed.

Other options are overwritten by these values:

Option                        | Value
----------------------------- | -----------------
Bgr image                     | `'https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/winter.jpg'`
Separate contacts             | `OFF`
Reduce contacts               | `ON`
Hide contacts separate lines  | `OFF`
Bgr colour - chat             | `rgba(255, 255, 255, 0.4)`
Bgr colour - contacts         | `rgba(255, 255, 255, 0.4)`
Header colour - chat          | `rgba(255, 255, 255, 0)`
Header colour - contacts      | `rgba(255, 255, 255, 0)`
Selected contact - bgr        | `rgba(255, 255, 255, 0.4)`
Selected contact - mark       | `#68bbe4`
Message bgr - you             | `#fff`
Message bgr - guest           | `#fff`
Text colour                   | `#313C4C`
Link colour                   | `#087eb9`
Notice colour                 | `#5cc0f2`
Read marker colour            | `#0af`
Input field bgr               | `rgba(255, 255, 255, 0.4)`
Input field text colour       | `#313C4C`


### <a name="preset-dream"></a>Dream
If this preset is select only
`Dark style`,
`Height offset - chat`,
`Height offset - contacts`,
`Width - chat`,
`Width - contacts`,
`Corner smooth - chat`,
`Corner smooth - contacts`,
option can be changed.

Other options are overwritten by these values:

Option                        | Value
----------------------------- | -----------------
Bgr image                     | `'https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/dream.png'`
Separate contacts             | `OFF`
Reduce contacts               | `ON`
Hide contacts separate lines  | `ON`
Blur intensity - chat         | `1px`
Blur intensity - contacts     | `1px`
Bgr colour - chat             | `rgba(255, 255, 255, 0.4)`
Bgr colour - contacts         | `rgba(0, 0, 0, 0.3)`
Header colour - chat          | `rgba(255, 255, 255, 0)`
Header colour - contacts      | `rgba(255, 255, 255, 0)`
Selected contact - bgr        | `rgba(255, 255, 255, 0.45)`
Selected contact - mark       | `#64d3ff`
Message bgr - you             | `#064d73`
Message bgr - guest           | `#400753`
Text colour                   | `#fff`
Link colour                   | `#64d3ff`
Notice colour                 | `#67b5ee`
Read marker colour            | `#65bfff`
Input field bgr               | `rgba(0, 0, 0, 0.2)`
Input field text colour       | `#fff`


### <a name="preset-office"></a>Office
If this preset is select only
`Dark style`,
`Height offset - chat`,
`Height offset - contacts`,
`Width - chat`,
`Width - contacts`,
`Corner smooth - chat`,
`Corner smooth - contacts`,
option can be changed.

Other options are overwritten by these values:

Option                        | Value
----------------------------- | -----------------
Bgr image                     | `'https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/office.jpg'`
Separate contacts             | `OFF`
Reduce contacts               | `OFF`
Hide contacts separate lines  | `OFF`
Blur intensity - chat         | `1px`
Blur intensity - contacts     | `1px`
Bgr colour - chat             | `rgba(0, 0, 0, 0.3)`
Bgr colour - contacts         | `rgba(0, 0, 0, 0.3)`
Header colour - chat          | `rgba(0, 0, 0, 0.0)`
Header colour - contacts      | `rgba(0, 0, 0, 0.0)`
Selected contact - bgr        | `rgba(0, 0, 0, 0.2)`
Selected contact - mark       | `#03b7e1`
Message bgr - you             | `#222`
Message bgr - guest           | `#222`
Text colour                   | `#fff`
Link colour                   | `#03b7e1`
Notice colour                 | `#03b7e1`
Read marker colour            | `#03b7e1`
Input field bgr               | `rgba(0, 0, 0, 0.2)`
Input field text colour       | `#fff`

<br>

***

## <a name="additional-backgrounds"></a> Additional backgrounds
Additional background image urls to use as the value of the [Bgr image](#bgr-image) option.

Image URL                                                                                       | Image source
----------------------------------------------------------------------------------------------- | --------------
`"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/christmas.jpg"`       | [image source](https://pixabay.com/photos/bag-celebration-christmas-december-21467/)
`"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/cookie.jpg"`          | [image source](https://pixabay.com/photos/christmas-new-year-s-eve-postcard-1911637/)
`"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/city.jpg"`            | [image source](https://pixabay.com/photos/canal-venice-italy-water-river-1209808/)
`"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/dock.jpg"`            | [image source](https://pixabay.com/photos/dock-lake-sunset-dusk-reflection-1365387/)
`"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/forest.jpg"`          | [image source](https://pixabay.com/photos/the-road-beams-path-forest-nature-815297/)
`"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/gift.jpg"`            | [image source](https://pixabay.com/photos/christmas-background-flat-lay-1911637/)
`"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/lake.jpg"`            | [image source](https://pixabay.com/photos/bled-winter-lake-slovenia-castle-2582655/)
`"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/lemon.jpg"`           | [image source](https://pixabay.com/photos/christmas-advent-cinnamon-2918569/)
`"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/mountain.jpg"`        | [image source](https://pixabay.com/photos/lake-snow-mountains-trees-1581879/)
`"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/travel.jpg"`          | [image source](https://pixabay.com/photos/old-journey-adventure-photo-map-1130731/)

Presets background image urls:

Preset    | Image URL                                                                                   | Image source
--------- |  ------------------------------------------------------------------------------------------ | --------------
`Default`   | `"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/default.jpg"`     | [image source](https://pixabay.com/photos/woman-kid-rain-leaf-umbrella-1807533/)
`Spring`    | `"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/spring.jpg"`      | [image source](https://pixabay.com/photos/tree-flowers-meadow-tree-trunk-276014/)
`Summer`    | `"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/summer.jpg"`      | [image source](https://pixabay.com/photos/sunset-tree-water-silhouette-1373171/)
`Autumn`    | `"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/autumn.jpg"`      | [image source](https://pixabay.com/photos/coffee-food-drink-hottest-leaves-3025022/)
`Winter`    | `"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/winter.jpg"`      | [image source](https://pixabay.com/photos/trees-winter-snow-white-cold-4830285/)
`Dream`     | `"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/dream.jpg"`       | [image source](https://pixabay.com/illustrations/abstract-background-wallpaper-1780185/)
`Office`    | `"https://raw.githubusercontent.com/DamianSowinski/whatsapp/master/images/office.jpg"`      | [image source](https://pixabay.com/photos/table-desk-notebook-potted-plant-869379/)

<br>

***

[🏠 Back to top](#table-of-contents)