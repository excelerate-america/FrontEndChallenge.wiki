#  Custom Theme and Styles

### 1 Install or reference the relevant font family and styles you need 
Make sure you install the specific fonts you want to use in the project. You can install via a npm package manager or  adding the webfot lin the the `_document.js` header area:

1. via npm package
[Fontsource](https://fontsource.org/) is a searchable source full self-hostable fonts bundled into individual NPM packages. It currently supports all Google Fonts and a small subset of other custom Open Source fonts that have been manually added.

Install the relevant fonts:
`yarn add @fontsource/sora @fontsource/roboto`

2. Google Font Link
search for the fonts, styles, and weights you want at [fonts.google.com](https://fonts.google.com/)
copy the link and  added to it inside the `<Head> ` element inside the `_document.js` file located I the `pages` folder
```
<Html>
<Head>
 <link
      href="https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,300;0,400;0,500;0,700;0,900;1,400&family=Sora:wght@300;400;500;600;700;800&display=swap"
            rel="stylesheet"
          ></link> 
</Head>
... 
</Html>
```

### 2 Update the Custom Theme to use the relevant Fonts:
Locate the `typography.js` file located: `src/theme/foundations/typography.js`
This file contains the `typography theme object`
locate the  `typography.fonts` object, and replace  current fontfamiles with your new or different families.
```
  fonts: {
    heading: `"Sora", sans-serif`,
    body: `roboto, sans-serif`,
    mono: `SFMono-Regular,Menlo,Monaco,Consolas,"Liberation Mono","Courier New",monospace`
  },
```
### 3 Reference one of the `typography.fonts` keys  in  `src/theme/styles/textStyles.ja` file:

For example: 
if you want to set up a custom `textStyle` called `newstyle1` and you want it to use font family  assigned to the `heading` key (sora in above example) it would look like this:

```
const textStyles = {
...

newstyle1: {
    fontFamily: 'heading',
    fontSize: 'lg1',
    fontWeight: 'bold',
    lineHeight: 'base1'
}
```
*fontSize, fontWeight, lineHeight can be referenced in the  `typography` object also*


### 4 Use the new textStyle in the code like so:

```
<Box textStyle='newstyle1' color='#00ff00'> Some text </Box>
```

## Additional Links

Using Fonts:
https://chakra-ui.com/guides/using-fonts
