In addition to the [default HubSpot modules](https://designers.hubspot.com/docs/building-blocks/modules/default-modules), the HubSpot CMS Boilerplate comes with five additional modules for the purpose of helping you get started and giving you a point of reference. For more information on building your own modules, [please reference this article](https://designers.hubspot.com/docs/building-blocks/modules). 

**Please note:** On fields that can be referenced by another field, we use field paths for field IDs in the `fields.json` of our modules. An example of this is where [this field](https://github.com/HubSpot/cms-theme-boilerplate/blob/master/src/modules/card-section.module/fields.json#L9) is referring to the field ID of [this field](https://github.com/HubSpot/cms-theme-boilerplate/blob/master/src/modules/card-section.module/fields.json#L27). We found that this approach was easier to read and maintain.

### Card section:

![Card section module](https://cdn2.hubspot.net/hubfs/7303166/Boilerplate/card-section.png)

The card section module features a repeater that allows you to easily add or remove cards that include an image, title, and summary text. 

### Customizable button:

![Customizable button module](https://cdn2.hubspot.net/hubfs/7303166/Boilerplate/customizable-button.png)

The customizable button module is a simple button that allows you to change the link and button text. 

### Menu section:

![Menu section module](https://cdn2.hubspot.net/hubfs/7303166/Boilerplate/menu-section.png)

The menu section module is a customized menu that leverages the [HubL menu function](https://designers.hubspot.com/docs/hubl/functions#menu) and [HubL menu node variables](https://designers.hubspot.com/docs/hubl/variables#menu-node-variables).  

### Pricing card:

![Pricing card module](https://cdn2.hubspot.net/hubfs/7303166/Boilerplate/pricing-card.png)

The pricing card module allows you to update the header, summary text, list items, list item icons, price, button text, and button link. 

### Social follow:

![Social follow module](https://cdn2.hubspot.net/hubfs/7303166/Boilerplate/social-follow.png)

The social follow module is a repeatable set of social icons that are used to link to social media accounts. There are several default social accounts available and an option to choose a custom icon from HubSpot’s set of icons included in the icon field. 