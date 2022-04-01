# Theme Overview

## Using Zendesk Guide Themes in Github

For more information on using Zendesk Guide Themes you can visit our readme and check the Zendesk theme development documentation. 

### Development tips

To develop theme modifications we recommend cloning this repo and [previewing the theme locally](https://support.zendesk.com/hc/en-us/articles/4408822095642-Previewing-theme-changes-locally) using the magento subdomain. You'll need an api-enabled role as well as a valid api token to use this functionality. 

To request these you can submit a JIRA ticket to the SWAT project at jira.corp.adobe.com using the component "ZD."


## Core Theming

All global styles and functions are located in [script.js]() and [style.css]()

## Business Logic

All business logic is encapsulated in asset modules and imported into the [document_head.hbs template]()

### External Dependencies

* [Bootstrap@5.1.0]()
* [jQuery@3.6.0]()
* [Hotjar]()
* [Algolia Search]()
* [Prism.js]()
* [Prism.css]()

### Internal Dependencies

* [Adobe FEDS library]()
** A GDPR module that allows users to select cookie setting preferences. (Located in header and footer templates)
* [magento.css]()
** A stylesheet for components used in business logic
* [magento.js]()
** A module housing all core business logic - entitlement management, form behavior, banner behavior, etc.
* [kb.js]()
** A module housing all article redirects 