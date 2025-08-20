# Design System for the Swiss Confederation

## Purpose

Delivering HTML structures, CSS assets and design elements to build frontends for the Swiss Administration websites.

## Content

- A storybook application presenting assets, components and layouts in isolation mode.
- A Nuxt application on which Storybook is based on
- A [Figma](https://www.figma.com/design/3UYgqxmcJbG0hpWuti3y8U/%F0%9F%87%A8%F0%9F%87%ADDesign-System-Core-Library?node-id=1-2) Library containing design assets, components and layout examples

## Project installation

```bash
# install dependencies
$ npm install
```

Adapt your Node version to `^20.17.0`, for example using `nvm`:

```bash
# Choose the right Node version
$ nvm use 20.17
```

## Run Storybook

```bash
# serve Storybook with hot reload
$ npm run dev

# or
$ npm run dev:storybook
```

## Run Nuxt application

```bash
# serve Nuxt application with hot reload
$ npm run dev:nuxt
```

## Run both Storybook and Nuxt

```bash
# serve both Storybook and Nuxt application
$ npm run dev:all
```

## Build Storybook

```bash
# build Storybook
$ npm run build
```

## Build CSS only

```bash
# build Storybook
$ npm run build-css
```

## Bootstrap Theme

This project now includes a Bootstrap-compatible theme that aims to replicate the look and feel of the Swiss Design System. This allows developers to use standard Bootstrap 5 markup and have it automatically styled to match the design system.

### How it works

The theme is built using SASS and is located in the `css/bootstrap-theme` directory. The main file is `custom.scss`, which overrides Bootstrap's default SASS variables and adds custom styles to match the design system.

The theme is compiled into `dist/bootstrap-theme.css` and is automatically included in all pages of the Nuxt application.

### Demo Pages

To showcase the Bootstrap theme, the following demo pages have been created within the Nuxt application:

-   **/bootstrap-complex**: A demonstration of a complex page layout with various components.
-   **/bootstrap-index**: A demonstration of an index/home page layout.
-   **/bootstrap-forms**: A comprehensive showcase of all form elements.
-   **/bootstrap-search-results**: A demonstration of a search results page.
-   **/bootstrap-news-list**: A demonstration of a news list page.

You can view these pages by running the Nuxt development server (`npm run dev:nuxt`) and navigating to the corresponding URLs (e.g., `http://localhost:3000/bootstrap-complex`).

# How to release

- Edit the `package.json` file and increment the `version` of the package, for example `1.0.0`
- Create and publish a new tag with the same version number as the one in the `package.json` file, with a `v` prefix, for example `v1.0.0`
- Create a new release on Github, document your changes, and name it for example `Release 1.0.0`

## CSS files

When a new `version` is pushed on the `main` branch, there is no automatic release of the CSS files at the moment. You need to release them manually on the github repository.

# Run visual regression testing

```bash
# run Chromatic
$ git checkout main
$ npm run test
```

This will run the test and provide an URL pointing to the Chromatic app. You can learn more about the Chromatic tool at [Chromatic's website.](https://www.chromatic.com/)

If you want to run the test before merging your branches into the `main` branch, you can first check out `stage`, merge your modifications onto this branch, and then run the regression visual test.
