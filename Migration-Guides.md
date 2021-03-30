# Q1 2021 - consent manager

1. create `./src/consent-manager.js` based on https://github.com/axe312ger/gatsby-mdx-suite/blob/master/examples/full/src/consent-manager.js
1. `yarn add @consent-manager/core @consent-manager/integration-matomo @consent-manager/interface-default`
1. delete any `privacy-manager` files if they got shadowed in your project
1. clean up `gatsby-config.js` base theme config and remove privacy config. Add missing integrations if needed to `./src/consent-manager.js` 
1. check if any components prototype does define a `.privacy` property. Migrate it to new consent-manager pattern. (Just renames atm)
1. ensure that `PrivacyShield` from consent-manager package is used

# Mid October 2020 - theme-ui removal

* src/gatsby-plugin-theme-ui/components.js -> src/gatsby-theme-mdx-suite-core/components.js
* src/gatsby-plugin-theme-ui/index.js & tailwind.config.js
* Reenable `tailwind.config.js` in `.gitignore`
* `layout.js`: Remove `<Styled.root>`& `<Global/>`. If you still need some of the styles, move them to css/tailwind base config
* gatsby-config.js: `const themeUiConfig = require('./src/gatsby-plugin-theme-ui')` -> `const themeConfig = require('./tailwind.config.js')`
* Remove all `import { Styled } from 'theme-ui'` and replace with `styled.h1` and so on


### `components.js`:

```diff
-import defaultComponents from 'gatsby-theme-mdx-suite-base/src/gatsby-plugin-theme-ui/components'
+import defaultComponents from 'gatsby-theme-mdx-suite-base/src/gatsby-theme-mdx-suite-core/components'
```

## Change theme config and context structure

* All theme config values are now kebab-case instead of camelCase
* `theme.fonts` -> `theme.fontFamily`
* `font-heading` -> `font-headline`
* `theme.breakpoints[0]` -> `theme.screens.sd`
* Convert color palette arrays to objects, also make sure to access colors now via `blue['500']` or use `selectColor()` helper
* Test if tailwind would compile our config: `npx tailwindcss build -c tailwind.config.js -o bar.css`


### Theme config is now done via `emotion-theming`

```diff
-import { useThemeUI } from 'theme-ui'
+import { useTheme } from 'emotion-theming'

-  const { theme } = useThemeUI()
+  const theme = useTheme()
```

### Breakpoints are now done via our own hook

```diff
-import { useBreakpointIndex } from '@theme-ui/match-media'
+import { useBreakpoint } from '@gatsby-mdx-suite/helpers/hooks/use-breakpoint'

-  const currentBreakpoint = useBreakpointIndex()
+  const breakpoints = useBreakpoint()

-  if (currentBreakpoint === 0) {
+  if (!breakpoints.md) {
```

### Reorganize dependencies

* remove lodash & theme-ui leftovers
* Add deepmerge, i18next, plugin-mdx, ... to peer dependencies
* Remove unused dependencies. https://www.npmjs.com/package/depcheck can help.

## Example `tailwind.config.js` config

```js
const plugin = require('tailwindcss/plugin')

const merge = require('deepmerge')
const defaultTheme = require('gatsby-theme-mdx-suite-base/tailwind.config.js')
const defaultTailwindTheme = require('gatsby-theme-mdx-suite-core/src/tailwind.default.config')

// Extend default theme
const config = merge(defaultTheme, {
  theme: {
    extend: {
      spacing: {
        'grid-gap': defaultTailwindTheme.spacing['8'],
        'content-gap': defaultTailwindTheme.spacing['8'],
        'content-column': '1280px',
      },
      colors: {
        background: 'transparent',
        'root-background': 'white',
        primary: '##c0ffee',
        sets: {
          'my-special-color-set': {
            background: '#bada55'
          }
        },
      },
    },
  },
  plugins: [
    // Overwrite global html elements
    plugin(function ({ addBase, config }) {
      addBase({
        h1: {
          fontWeight: config('theme.fontWeight.bold'),
        },
        h2: {
          color: 'tomato',
        },
      })
    }),
  ],
})

// Overwrite config values
config.theme.extend.fontFamily.headline = [
  'Comic Sans MS',
  ...defaultTailwindTheme.fontFamily.sans,
]

module.exports = config
```



# Pre August 2020 - Project restructuring

This writeup helps you to migrate your pre mid-july Gatsby MDX Suite project.

We assume that your project has little to no adjustments to the default setup. Be aware that blindly following these instructions might break your project.

## Core migration

### Reorganize file structure

* delete scripts folder
* delete `gatsby-browser.js` (if you use custom icons, shadow `gatsby-theme-mdx-suite-base/src/icons`)
* delete `gatsby-ssr.js`
* move `icon.svg` & `logo.svg` to `src/gatsby-theme-mdx-suite-base/assets/`

### package.json

* remove `generate-tailwind-config`,`predevelop`,`prebuild` and `postinstall`
* replace dev script with `"develop": "gatsby develop",`

### dependencies

remove the following:

```sh
yarn remove @gatsby-mdx-suite/i18n @gatsby-mdx-suite/menu @gatsby-mdx-suite/seo gatsby-theme-mdx-suite i18next @mdx-js/react @babel/node @react-hook/window-size @theme-ui/tailwind babel-preset-gatsby fs-extra gatsby-plugin-react-svg gatsby-plugin-sharp gatsby-plugin-sitemap  gatsby-source-contentful gatsby-transformer-inline-svg gatsby-transformer-sharp gatsby-transformer-sqip react-scrolllock theme-ui

yarn remove @babel/core gatsby-transformer-video rimraf nodemon

yarn remove gatsby-plugin-emotion gatsby-plugin-netlify-cache gatsby-transformer-remark prismjs
```

Add these:

`yarn add gatsby-theme-mdx-suite-core gatsby-theme-mdx-suite-base`

Upgrade the last dependencies:

`yarn upgrade-interactive --latest`


### config

* `gatsby-config.js`
  * replace `gatsby-theme-mdx-suite` with `gatsby-theme-mdx-suite-core`
  * add `gatsby-theme-mdx-suite-base`
  * remove: `gatsby-source-contentful`
  * remove: `gatsby-plugin-react-svg`
  * remove: `gatsby-transformer-sharp`
  * remove: `gatsby-transformer-sqip`
  * remove: `gatsby-transformer-inline-svg`
  * remove: `gatsby-plugin-sharp`
  * remove: `gatsby-plugin-sitemap`
  * add: `const themeUiConfig = require('./src/gatsby-plugin-theme-ui')` and add `themeUiConfig,` to the options of `gatsby-theme-mdx-suite-core`

* `src/gatsby-theme-ui/components`
  * add default components: `import defaultComponents from 'gatsby-theme-mdx-suite-base/src/gatsby-plugin-theme-ui/components'`
  * these are the default components at the moment: `Center, Claim, ColorSet, Column, Columns, CTA, Font, Gap, Grid, Icon, Image, Link, List, ListItem, ResponsiveTextBlock, Section, TextBlock`

### refactorings

* move the projects custom `layout.js` to `src/gatsby-theme-mdx-suite-base/components/layout/layout.js`

#### `src/gatsby-plugin-theme-ui/index.js`

* migrate to require
* import default: `const themeUiConfig = require('./src/gatsby-plugin-theme-ui')`
* add `themeUiConfig,` to core theme config
* `sizes` is now called `spacing` and all values are camel case

#### imports

* update `const { createPath } = require('@gatsby-mdx-suite/i18n/helpers')` to `const { createPath } = require('@gatsby-mdx-suite/helpers/routing')`

* Replace templates with new ones or update template structure for new queries & context merger

* Replace `@gatsby-mdx-suite/i18n/helpers` with `@gatsby-mdx-suite/helpers/routing`

* Replace `'@gatsby-mdx-suite/menu` with `'gatsby-theme-mdx-suite-base/src/components/menu`


## Optional: Blog

* Install `yarn add gatsby-theme-mdx-suite-blog`
* Add `gatsby-theme-mdx-suite-blog` to `gatsby-config.js`
* Remove old `<BlogPostListing />` component
* Remove blog post page creation from `gatsby-node.js`
* Delete `templates/blog-post.js`
* Do not overwrite hardcoded blog page with Contentful page:

```js
// Ensure we do not overwrite out blog post listing
if (slug === 'blog') {
  return
}
```

## Final 🏁

* Use `npm run lint` to locate broken files / file with old imports
* Run `depcheck --ignore-dirs '.cache,public' .` and remove old dependencies
* Run `yarn && yarn upgrade-interactive --latest` to be sure everything is fine & up2date
* Messy dependencies might even result in shadowing issues and missing MDX components. Clean up your `yarn.lock` via `rm -rdf node_modules yarn.lock && yarn`
* Run `gatsby clean && npm run develop` for a 100% cold build test
