Welcome to the poco-knowledgebase wiki!
Steps to setup Docusaurus . . .

## Heading 2 
1) Installation 
Install Docusaurus using command `npx create-docusaurus@latest my-website classic`
  *   my-website -> name of project
  *   classic -> theme used 
  *   [Official Documentation ](https://docusaurus.io/docs)

2) Commands to run the project 
  *   first build the project using  `npm run build`
  *   run server using `npm run start`.

3) Configuration 
     you should not have to write your docusaurus.config.js from scratch even if you are developing your site. All templates come with a docusaurus.config.js  ,that includes defaults for the common options.

 *   [Site metadata](https://docusaurus.io/docs/configuration#site-metadata)
 *   [Deployment configurations](https://docusaurus.io/docs/configuration#deployment-configurations)
 *   [Theme, plugin, and preset configurations](https://docusaurus.io/docs/configuration#theme-plugin-and-preset-configurations)
 *   [Custom configurations](https://docusaurus.io/docs/configuration#custom-configurations)

 Site metadata consists of title, url, baseUrl, and favicon. all of which is necessary 
 
 Deployment configurations such as projectName, organizationName, and optionally deploymentBranch are used when you deploy your site with the deploy  
 command.

 List the [themes](https://docusaurus.io/docs/using-plugins#using-themes), [plugins](https://docusaurus.io/docs/using-plugins), and [presets](https://docusaurus.io/docs/using-plugins#using-presets) for your site in the themes, plugins, and presets fields, respectively. These are typically npm packages:
 
add tsconfig.json for compiler option 
```typescript 
{
  // This file is not used in compilation. It is here just for a nice editor experience.
  "extends": "@tsconfig/docusaurus/tsconfig.json",
  "compilerOptions": {
    "baseUrl": "./poco-knowledgebase/"
  }
}
```
4) Deployment 
 The static website is hosted using github pages. Under setting section of repository select `pages` from the sidebar . Under `build and deployment` select `source` as `deploy from a branch` and source as /root.

add new folder in repo name `.github/workflow` place a file `deploy.yml`. copy the folloing code 
``` Markdown
name: Deploy to GitHub Pages

on: 
  push: 
    branches: 
      - master
    # Review gh actions docs if you want to further define triggers, paths, etc
    # https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#on

jobs: 
  deploy: 
    name: Deploy to GitHub Pages
    runs-on: ubuntu-latest
    steps: 
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with: 
          node-version: 18
          cache: npm

      - name: Install dependencies
        run: npm install
      - name: Build website
        run: npm run build

      # Popular action to deploy to GitHub Pages:
      # Docs: https://github.com/peaceiris/actions-gh-pages#%EF%B8%8F-docusaurus
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with: 
          github_token: ${{ secrets.GITHUB_TOKEN }}
          # Build output to publish to the `gh-pages` branch:
          publish_dir: ./build
          # The following lines assign commit authorship to the official
          # GH-Actions bot for deploys to `gh-pages` branch:
          # https://github.com/actions/checkout/issues/13#issuecomment-724415212
          # The GH actions bot is used by default if you didn't specify the two fields.
          # You can swap them out with your own user credentials.
          user_name: vcpoco
          user_email: vedic.c@pococare.com
```
now each commit will trigger updated site build
