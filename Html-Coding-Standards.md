
## General

A clear, clean and concise HTML structure is necessary for semantics, flexibility, search engines and accessibility. The markup structure provides all the necessary hooks for scripting and behavior, so it's important that the appropriate HTML structure is used.

The flexible nature of HTML markup and how loosely browsers interpret it sometimes lends itself to inconsistencies not always being discovered immediately. This means it's necessary for care to be taken in crafting a document's structure.

JavaScript must never be used to write core content to the page. To help with search engine optimisation, accessibility and web performance, mark-up generated via JavaScript must be used sparingly.

## Doctype

A proper doctype must be included at the top of every HTML document. This stops browsers from  [triggering quirks mode](https://developer.mozilla.org/en-US/docs/Web/HTML/Quirks_Mode_and_Standards_Mode). The HTML5 doctype is favoured.

    <!doctype html>

## [](https://github.com/telegraph/coding-standards/wiki/HTML#character-encoding)Character Encoding

All HTML should be delivered as UTF-8 as this has the best internationalisation support. This encoding must be set in both the HTTP header and via a meta tag in the head of the document. The meta tag must be set as high up in the head as possible.

    <meta charset="UTF-8">

## Semantic Mark-up

Semantic HTML is incredibly important for the foundations for the work that we do. Semantic mark-up gives meaning to the content rather than the presentation. This means the page or application will have meaning regardless of the browser that is used.

A well-written HTML document will make appropriate use of semantic elements which leaves the presentation layer to be controlled solely by the CSS files.

To provide additional semantic value to our documents, make use of  [HTML5 elements](https://html.spec.whatwg.org/multipage/sections.html#sections)  such as  `<header>`,  `<article>`  and  `<section>`  where appropriate.

## Headings

-   All page headings must use the valid and semantic heading element (`<h1-h6>`).
-   The  `<h1>`  must be used for the subject of the page.
-   They must be used to present the structure of the page.
-   They must not be used for styling or editorial emphasis.
-   They must be ordered hierarchically and none should be ommitted.

## Lists

-   Valid list types are  `<ol>`,  `<ul>`  and  `<dl>`.
-   Ordered lists  **must**  only be used when the editorial ordering is significant.
-   Unordered lists  **must**  only be used when the editorial ordering is not significant.
-   Definition lists  **must**  only be used to define terms along with their definitions.
-   At least one child element  **must**  be present for each list used.

## Anchors and Links

-   All links  **must**  have absolute or relative URLs to user-readable content.
-   Links  **must not**  contain any inline JavaScript calls.
-   [For security](https://developers.google.com/web/tools/lighthouse/audits/noopener), any link to an external page using  `target="_blank"`  must also specificy  `rel="noopener"`.

## Paragraphs

-   Bodies of text  **must**  be formed and separated using  `<p>`.
-   `<br />`  **must not**  be used to separate paragraphs or lines of text.

## Tables

-   Tables  **must not**  be used for page layout or presentation. They are for tabular data.
-   The  `<caption>`  element  **must**  be used to describe the purpose of the table.
-   `<thead>`  and  `<tbody>`  **must**  be used to denote the proper structure of the data.


## Forms

-   Any area that requires user input  **must**  use the  `<form>`  element.
-   The form  `action`  attribute must link to a page with readable content.
-   Form elements  **must not**  be nested.
-   When text is used to label a form element, the  `<label>`  tag  **must**  be used.
-   The label tag  **must**  speficiy the  `for`  attribute with a paired  `id`  on the element.

## Attributes

-   All attributes  **must**  be surrounded by double quotes.

<form class="registration-form" action="/register" method="POST">

-   `width`  and  `height`  **must**  only be used for images and other embedded media.
-   The  `style`  attribute  **must not**  be used as CSS is favoured for presentation.
-   Only one  `id`  **must**  be used in a single document and  `class`  can be repeated and used for styling.
-   Class names  **must**  be in the  [Block Element Modifier (BEM)](http://getbem.com/introduction/)  style.

## Self-closing Tags

[Void elements](https://www.w3.org/TR/html5/syntax.html#void-elements)  do not require closing like other elements on the page.

    <!-- Closing "/" is not required -->
    <img src="/cat.jpg" alt="Cat">

    <!-- Other elements require them -->
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit:</p>
    <ul>
        <li>Vero sunt veritatis magni sit odit.</li>
        <li>voluptatum ratione suscipit.</li>
    </ul>

Invalid mark-up will lead to bugs in page rendering, DOM interpretation, or even how styles are applied, so it should be avoided at all times.

