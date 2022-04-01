# Theme Overview

## Using Zendesk Guide Themes in Github

For more information on using Github to update Zendesk Guide themes check out [this documentation](https://support.zendesk.com/hc/en-us/articles/4408832476698-Setting-up-the-GitHub-integration-with-your-Guide-theme). 

### Development

To develop theme modifications we recommend cloning this repo and [previewing the theme locally](https://support.zendesk.com/hc/en-us/articles/4408822095642-Previewing-theme-changes-locally) using the magento subdomain. You'll need an api-enabled role as well as a valid api token to use this functionality. 

To request these you can submit a JIRA ticket to the SWAT project at [jira.corp.adobe.com](jira.corp.adobe.com) using the component "ZD."

Make sure to update the version in the [manifest.json file](https://github.com/magento-kb/guide_theme/blob/master/manifest.json). Version Logs must be updated for Zendesk to deploy theme changes. 

Once your changes have been completed, please submit a detailed PR with your changes for us to merge into the mainline. 

### Deployment 

Only a Guide Manager can deploy changes to the Guide Theme. If you are not an active Guide Manager in our production instance you'll need to request a deployment. 

To do this please submit a JIRA ticket to the SWAT project at [jira.corp.adobe.com](jira.corp.adobe.com) using the component "ZD."

## Core Theming

Magento's Zendesk Guide Theme is based on the Zendesk Copenhagen theme.

For more information on modifying themes checkout [this page](https://github.com/magento-kb/guide_theme/wiki/Copenhagen-Theme-by-Zendesk).

All global styles and functions are located in [script.js](https://github.com/magento-kb/guide_theme/blob/master/script.js) and [style.css](https://github.com/magento-kb/guide_theme/blob/master/style.css)

## Business Logic

All business logic is encapsulated in asset modules and imported into the [document_head.hbs template](https://github.com/magento-kb/guide_theme/blob/master/templates/document_head.hbs)

### External Dependencies

* [Bootstrap@5.1.0]()
* [jQuery@3.6.0]()
* [Hotjar]()
* [Algolia Search]()
* [Prism.js]()
* [Prism.css]()

### Internal Dependencies

* [Adobe FEDS library](https://wiki.corp.adobe.com/display/adobedotcom/FEDS+-+Integration+Guide)
> A GDPR-related module that allows users to select cookie setting preferences. Core functionality located in header and footer templates. For more information see [FEDS integration guide](https://wiki.corp.adobe.com/pages/viewpage.action?spaceKey=adobedotcom&title=FEDS+-+Integration+guide+for+Privacy+Standalone+consumers)
* [magento.css]()
> A stylesheet defining components used in business logic
* [magento.js]()
> A module housing all core business logic - entitlement management, form behavior, banner behavior, etc.
* [kb.js]()
> A module housing all article redirects 
