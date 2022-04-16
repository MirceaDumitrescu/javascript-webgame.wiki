
Our naming convention for classes is structured around readbility, scalability and  [single responsibility](https://en.wikipedia.org/wiki/Single_responsibility_principle). It can be separated into three main categories:

1.  [Elements](https://github.com/telegraph/coding-standards/wiki/Front-End-Naming-Convention#elements)
2.  [Components](https://github.com/telegraph/coding-standards/wiki/Front-End-Naming-Convention#components)
3.  [Utilities](https://github.com/telegraph/coding-standards/wiki/Front-End-Naming-Convention#utilities)

## Elements

Elements are single items that sit inside your component. For example:

`elements/byline/byline.scss`

    .e-byline {
    	display: flex;
    }

`elements/standfirst/e-standfirst.scss`

    .e-standfirst {
    	text-transform: lowercase;
    }

    .e-standfirst--large {
    	text-transform: uppercase;
    }

## Components

Components are made up of multiple elements:

`components/card/card.scss`

    <article class="card">
    	<p class="e-standfirst">Lorem Ipsum Dolor Sit Amet</p>
    	<span class="e-byline">By Author Name</span>
    </article>
    
    .card {
    	display: flex;
    }

Unlike  **utilities**, elements are not immutable and can be modified by their parent component. For example:

    .card--is-premium {	
    	.e-standfirst {
    		width: 50%;		
    	}
    	
    	.e-byline {
    		width: 50%;
    	}
    }

## Utilities

Utilities should be:

-   Easy to understand
-   Execute a single function (e.g.  `.u-heading-1`)
-   They should be  immutable

Utilities can often be misused to serve more complicated purposes. For example, while an accordion may serve a single function, it is both configurable and could be implemented differently depending on the use-case. Therefore it should be a  component constructed from elements.

## BEM

The above naming convention should still adhere to the  [BEM](http://getbem.com/)  methodology. For example:

    // Block
    .e-button {
    	display: flex;
    }
    
    // Element
    .e-button__link {
    	padding: 10px;
    }
    
    // Modifier
    .e-button--is-premium {
    	font-style: italic;
    }

## Changes in state

Elements or components could sometimes change in state, a navigation item could be active or an accordion item could be open.

For these situations then classes should be used with an  `is-`  prefix.

    <nav class="navigation">
    	<ul class="navigation__list">
    		<li class="navigation__item is-active">Home</li>
    		<li class="navigation__item">Business</li>
    	</ul>
    <nav>

The classes used should describe the action and be self explanatory.

Some more examples:

is-open
is-closed
is-wide
is-error
is-sticky

## JavaScript

JavaScript logic should  **never**  be assigned to any of the classes associated with styling. In most cases logic should be associated with  `data`  attributes, however in some scenarios a  `js-`  prefix can be applied to the class name.

## Reference

-   [rscss Documentation](https://rscss.io/index.html)
-   [BEM](http://getbem.com/)

## Appendix

### Immutable Classes

Classes that should never be modified, making them more dependable. Without it you run the risk of something like:

    .my-page--red-theme {
    	.black {
    		color: red;
    	}
    }