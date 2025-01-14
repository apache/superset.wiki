Core tenets/opinions:
* Superset should have *its own* theme that we maintain, so we can have proper support (version control, semVer) of that theme, and be flexible in adding/changing themes in our codebase more adaptively than before.
* Since we like AntD's theming semantics, we can and should cherry-pick these ideas for the time being as we develop our core theme
* There may be any number of "package themes" (AntD, Echarts, AG Grid, etc) in Superset at any time. These themes should be derivative (generated) from the Superset Theme
* Those "package themes" should be replaceable and overridable by a Superset Theme author.

So... let's say we have a Superset Theme object, and it "borrows" some semantics from AntD. We could arrange things to cascade like so:

```mermaid
flowchart TD
  ST[SupersetTheme] --> ANT[AntD Theme];
  ST --> AG[AG Grid Theme];
  ST --> EC[ECharts Theme];
  ST --> OT[...Others];
  ANT --> TP[ThemingProvider];
  AG --> TP;
  EC --> TP;
  OT --> TP;
 ```

```js
  export const SupersetTheme = {
    colorPrimary: '#1a6ae3', // AntD concept
    colorBg: '#FFFFFF', // AntD concept
    buttonColor: '#ff0000' // we add this because we want to allow customization
    ...
  }
```

```js
  import { SupersetTheme } from '...';
    
  export const AntdTheme = {
    colorPrimary: SupersetTheme.colorPrimary // 1:1 mapping from SupersetTheme
    colorBg: SupersetTheme.colorPrimary, // 1:1 mapping from SupersetTheme
    components: {
      Button: {
        colorPrimary: SupersetTheme.buttonColor, // wired more purposefully to our own semantics 
        algorithm: true, // Enable algorithm
      }
    },
  }
```

```js
  import { SupersetTheme } from '...';
  
    components: {
      Button: {
        colorPrimary: '#00b96b',
        algorithm: true, // Enable algorithm
      },
      Input: {
        colorPrimary: '#eb2f96',
        algorithm: true, // Enable algorithm
      }
    },
```