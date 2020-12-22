In addition to the [default HubSpot modules](https://designers.hubspot.com/docs/building-blocks/modules/default-modules), the HubSpot CMS Boilerplate comes with five additional modules to help give you a point of reference when building out your own modules. For more information on building your own modules, [please reference this article](https://designers.hubspot.com/docs/building-blocks/modules). 

**Please note:** For module fields that can be referenced by another module field, we use field paths for the field IDs in the `fields.json` of our modules. An example of this is where [this card group field](https://github.com/HubSpot/cms-theme-boilerplate/blob/master/src/modules/card-section.module/fields.json#L9) is referring to the field ID of [this card title field](https://github.com/HubSpot/cms-theme-boilerplate/blob/master/src/modules/card-section.module/fields.json#L27) so that the card group field can be ordered based on the text in the card title field. We found that this approach was easier to read and maintain.

## The five additional modules that are included in the HubSpot CMS Boilerplate are:

### Card section:

<img src="https://f.hubspotusercontent10.net/hubfs/7303166/Boilerplate/card-section.png" width="500">

The card section module features a [repeatable group of fields](https://developers.hubspot.com/docs/cms/building-blocks/module-theme-fields-overview#repeaters) that allows you to add or remove a card that includes an image, title, and summary text. 

### Customizable button:

<img src="https://cdn2.hubspot.net/hubfs/7303166/Boilerplate/customizable-button.png" width="500">

The customizable button module is a simple link that is styled to look like a button which allows you to change the link and text.

### Menu section:

<img src="https://cdn2.hubspot.net/hubfs/7303166/Boilerplate/menu-section.png" width="500">

The menu section module is a customized menu that leverages the [HubL menu function](https://designers.hubspot.com/docs/hubl/functions#menu) and [HubL menu node variables](https://designers.hubspot.com/docs/hubl/variables#menu-node-variables).  

### Pricing card:

<img src="https://cdn2.hubspot.net/hubfs/7303166/Boilerplate/pricing-card.png" width="500">

The pricing card module is a pricing card that allows you to change the header, summary text, list items, list item icons, price, button text, and button link. 

### Social follow:

<img src="https://cdn2.hubspot.net/hubfs/7303166/Boilerplate/social-follow.png" width="500">

The social follow module is a [repeatable set]((https://developers.hubspot.com/docs/cms/building-blocks/module-theme-fields-overview#repeaters) of social icons that are used to link to social media accounts. There are several default social accounts available and an option to choose a custom icon from HubSpot’s set of icons included in the [icon field](https://developers.hubspot.com/docs/cms/building-blocks/module-theme-fields#icon). 