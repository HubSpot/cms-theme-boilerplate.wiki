The HubSpot CMS Boilerplate is designed to work with both [local development](https://designers.hubspot.com/docs/tools/local-development) and the HubSpot Design Tools. To get started, you will need to have [Node.js](https://nodejs.org) installed. Before getting started, we strongly suggest that you set up a [HubSpot CMS Developer Sandbox](https://offers.hubspot.com/free-cms-developer-sandbox). To download the HubSpot CMS Boilerplate project using the HubSpot CMS CLI:

1. Navigate to the directory that you want to use for your project
2. Run `npx @hubspot/create-cms-project <directory>` to create a project from the boilerplate
3. Create a `hubspot.config.yml` file and [configure](https://designers.hubspot.com/docs/tools/local-development#2-set-up-your-configuration-file) the CLI so that you can upload files to the HubSpot portals that you use
4. Run `npx hs watch --portal=<portal> src <directory>` to upload all the files in the boilerplate and [watch for changes](https://designers.hubspot.com/docs/tools/local-development-reference#watch) to files in the `src` directory

For more information please reference our [HubSpot CMS Boilerplate page](https://designers.hubspot.com/docs/building-blocks/themes/hubspot-cms-boilerplate).