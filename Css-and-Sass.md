

CSS should be used to help with the separation of content from presentation and design. It should be written in a readable manor and compression left for the build process and tooling.

## Formatting

Some top level rules to follow when writing Sass or CSS:

Use a new line for every selector and every property.
Use a single space before the opening brace in a set of rules.
Use lowercase for elements and hex values, e.g.  `#aaaaaa`.
Use one level of indentation for each declaration.
Use a single blank line between sets of rules.
Add a single space between the property and value, for example:  `prop: value;`  and not  `prop:value;`
Use double quotes for quoted values.
Always include a semi-colon at the end of the last declaration.
Units can be left off for 0 values.
Hex codes must always be 6 characters long, i.e.  `color: #ffffff;`
Attributes within a selector must be in alphabetical order.
Shorthand is only appropriate when all values are being updated on purpose:

    // Incorrect as right is already 0
    padding: 10px 0 10px 10px;


    // Correct
    padding-bottom: 10px;
    padding-left: 10px;
    padding-top: 10px;

Some more well formed CSS:

    .component {
        background-color: #000000;
        color: #ffffff;     
        padding: 10px;
    }
    
    .component,
    .another-component {
        align-items: center;
        display: flex;
        flex-wrap: wrap;
    }

## Specificity

### Important

The use of  `!important`  should only be considered for helper classes or if it is a requirement to override third party, inline, styles.

## Selectors

### Universal

Avoid all universal selectors (`*`). Components and styles will be shared on pages and these selectors will cause unforeseen problems.

### Type

Avoid the use of top level type selectors. Components and styles will be shared on pages and these selectors will cause unforeseen problems. Adding descendant selectors also uses more CPU power to do selector matching.

    // Avoid
    div {}
    span {}
    .component a {}

### ID

Never use ID selectors. The high specificity can cause unexpected issues between styles.

### Class

Class names should be in the  [Block Element Modifier (BEM)](http://getbem.com/introduction/)  style. BEM allows for clean, reusable code, that makes a clear connection between the HTML 'component' and its styles.

Avoid PascalCase and camelCase - hyphenated classes are preferred.

    // Block
    .navigation {}
    
    // Element
    .navigation__item {}
    
    // Modifier
    .navigation--primary {}

### Compound

Never go more than two levels deep with compound selectors. If the BEM syntax is followed carefully then this should mitigate the need for these type of selectors.

```
.parent {}

.parent.child {}

```

### Pseudo-classes and elements

Only  `::before`  and  `::after`  are acceptable pseudo elements. With the use of BEM, all others should be avoided and classes should be favoured. For pseudo-classes, only ones related to links or inputs are considered acceptable practice. This will help reduce the specificity complexities.

    .component {
        &::before {}
    
        &::after {}
    }
    
    .component__link:hover {}

## Comments

Comment as much as you can for clarity. Where applicable, for a component, comment out a piece of markup to help define the context of the CSS. Comments should have a new, empty, line above them and be above the CSS selector.

## Sass specific rules

-   We don't promote the use of the  `@extend`  operator. It can generate unexpected results in compiled CSS.
-   `&`  should only be used for pseudo selectors
-   Nesting selectors is only acceptable for pseudo classes/elements and for children of modifiers

Some well formed Sass examples:

    // Avoid
    .component {
        background-color: #000000;
        
        &__child {}
    
        .child {}
    }
    
    // Favoured
    .component {
        &::before {}
    
        background-color: #000000;
    }
    
    .component__child {}
    
    .component__link:hover {}
