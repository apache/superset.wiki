### Overview

**Button variants:**
1. Primary
2. Secondary
3. Tertiary
4. Destructive

![Frame 226](https://user-images.githubusercontent.com/812905/114468432-53ec4d80-9ba0-11eb-9ecf-4c4c6da37432.png)

**Button styles:**
Each button variant has three styles:
 1. Text
 2. Icon+text
 3. Icon only

![Frame 226 (1)](https://user-images.githubusercontent.com/812905/114468943-19cf7b80-9ba1-11eb-8038-0baa30bdb651.png)

Primary buttons have a fourth style
4. dropdown.

**Usage**
Buttons communicate actions that users can take. Do not use for navigations, instead use links.

**Purpose**

| example | description |
| ------- | ----------- |
| ![Primary](https://user-images.githubusercontent.com/812905/114471863-22768080-9ba6-11eb-89dd-28f433d6a3f6.png) | Primary - Main call to action, just 1 per page not including modals or main headers |
| ![Secondary](https://user-images.githubusercontent.com/812905/114471875-260a0780-9ba6-11eb-94f2-9c3a6fd8cf11.png) | Secondary - Secondary actions, always in conjunction with a primary |
| ![Tertiary](https://user-images.githubusercontent.com/812905/114471882-299d8e80-9ba6-11eb-92bf-c993b98338f7.png) | Tertiary - For less prominent actions; tertiary buttons can be used in isolation  or paired with a primary button when there are multiple calls to action. |
| ![Destructive](https://user-images.githubusercontent.com/812905/114471887-2acebb80-9ba6-11eb-95f8-05dd67c9c69a.png) | Destructive - For actions that could have destructive effects on the user’s data  (for example, delete or remove) |



### Format

**Anatomy**
The button text is always centered. By default Superset uses the Label style for all button labels. If a text label is not used, an icon should be present to signify what the button does.
In a button that uses an icon and text, position the icon to the left of the text.

![Anatomy](https://user-images.githubusercontent.com/812905/114472012-6073a480-9ba6-11eb-90fe-65e61fd68ca3.png)

**Button size**
• The default button size is 160/32 (width/height). 
• The button width can get smaller if the space it needs to occupy is less than the default size. The minimum padding in this case is 8px around the text.
• The text is 11px, Inter, Medium and all caps
• The corners have a rounded radii of 4px 
• Ideally try to use the default button size for all use cases unless the parent container is less than the default button width.

![Group 66](https://user-images.githubusercontent.com/812905/114472172-a0d32280-9ba6-11eb-8ce0-78f31439e84b.png)

![Frame 284](https://user-images.githubusercontent.com/812905/114472462-1b03a700-9ba7-11eb-9937-0a3105376b3c.png)

**Button groups** 
Group buttons that have a relationship. Too many calls to action will overwhelm and confuse users so they should be avoided. Even secondary buttons can have too much visual weight. It is recommended to use tertiary or ghost buttons in layouts with more than three calls to action.

![Frame 284](https://user-images.githubusercontent.com/812905/114472306-d37d1b00-9ba6-11eb-9dc9-b0ed37c3d0e9.png)

![Frame 269](https://user-images.githubusercontent.com/812905/114472303-d1b35780-9ba6-11eb-9f2f-b6c89121b0b6.png)

All buttons in a button group should try to use the same style. There may be cases where a combination of styles are used in the same button group as long as all actions are clear to users.

![Frame 281](https://user-images.githubusercontent.com/812905/114472544-46869180-9ba7-11eb-908f-cc89fb9826aa.png)

**Order**
You don’t necessarily need to use the buttons in the order that their labels imply. For example, you don’t always need to use the secondary button as the second button in your layout. The most important thing is to establish a visual hierarchy between the buttons in your UI. Keep these best practices in mind.

**Spacing**
In a button group, buttons should be spaced 8px away from each other vertically or horizontally.

![Frame 274](https://user-images.githubusercontent.com/812905/114472543-45edfb00-9ba7-11eb-8613-dc2183c097b2.png)

### Content

**Text labels**
Button labels need to be clear and predictable. Button labels should clearly indicate the action of the button. To provide enough context, use the {verb} + {noun} format except in the case of common actions like “Done”, “Close”, “Cancel”, “Add”, or “Delete”.

There are exceptions to this rule for situations in which button length could cause problems in compact UIs or negatively impact translation, but the {verb} + {noun} formula is still best practice.

![Frame 267](https://user-images.githubusercontent.com/812905/114472541-45556480-9ba7-11eb-9dc1-ea6296a04092.png)