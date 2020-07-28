## How test features and bugfixes while development with my custom project?

1. Copy your project into `examples`
1. `cd` into your project directory
1. Remove these `rm -rf yarn.lock node_modules`
1. Run `yarn`
1. Cleanup cache: `gatsby clean`
1. Start development server `npm run develop`