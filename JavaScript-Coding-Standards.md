
## Separation Of Concerns

-   Methods should adhere to the  [single responsibility principle](https://en.wikipedia.org/wiki/Single_responsibility_principle). This minimises bugs, improves readability and makes the code easier to test:

#### Bad

    function setTrackingLocalStorage() {
    	const items = document.querySelectorAll('[data-js]');
    
    	items.forEach(item => {
    		item.addEventListener('click', () => {
    			const dashedText = item.innerHTML.trim().replace(/[,\s]+/g, '-');
    			const trackingItem = {
    				currentPage: window.location.href,
    				destination: dashedText
    			};
    
    			localStorage.setItem( 'tracking', JSON.stringify( trackingItem ) );
    		});
    	});
    }

-   Difficult to test - there's too much happening in one function so the test would account for multiple scenarios
-   Harder to read - it's less clear what's happening at which point
-   Not reusable - there are chunks of code such as replacing spaces with dashes and setting the  `localStorage`  item which could be used elsewhere

#### Good

    function init() {
    	const items = document.querySelectorAll( '[data-js]' );
    
    	items.forEach( item => bindClickListeners( item ) );
    }
    
    function bindClickListeners( item ) {
    	item.addEventListener( 'click', () => {
    		setLocalStorage( 'tracking', getTrackingItem( addDashes( item.innerHTML ) ) );
    	});
    }
    
    function addDashes( str ) {
    	return str.trim().replace(/[,\s]+/g, '-');
    }
    
    function getTrackingItem( destination ) {
    	return {
    		currentPage: window.location.href,
    		destination: destination
    	}
    }
    
    function setLocalStorage( name, item ) {
    	localStorage.setItem( name, JSON.stringify( item ) );
    }

-   Each method is testable and performs one function
-   The methods are short and easy to read
-   The methods are reusable which avoids duplication

## Comments

JavaScript should be well commented, following the  [JSDoc](https://devdocs.io/jsdoc/)  standard:

    // Bad
    function addDashes( str ) {
    	return str.trim().replace(/[,\s]+/g, '-');
    }

    // Good
    /**
     * Replaces spaces with dashes
     * @todo Add to a util helper class
     * @param {string} str - the string we want to replace spaces with dashes
     * @return {string} - the input string with dashes
     */
    function addDashes( str ) {
    	return str.trim().replace(/[,\s]+/g, '-');
    }

## Mutations

Avoid coercion and never mutate from an original type:

    // Bad
    let foo = 'bar';
    
    // Coerced to Boolean
    foo = (name === 'bar');
    
    // Good
    const foo = 'bar';
    
    const isBar = (foo === 'bar');

## Syntax

-   Our  [eslint](https://eslint.org/docs/rules/)  configuration can be found  [here](https://github.com/).

### Variables

Use  `const`, avoiding  `var`. If you need to reassign a value, use  `let`. Using  `var`  will result in global variables and pollutes the global namespace:

    // Bad
    var foo = 'bar';
    
    // Good
    const foo = 'bar';
    
    -   Note that  `let`  and  `const`  are block scoped:
    
    function () {
    	const foo = bar;
    };
    
    // ReferenceError
    console.log( foo );

### Objects

Use literal syntax for creation:

    // Bad
    const foo = new Object();
    
    // Good
    const foo = {};

### Functions

Most methods should be associated with a  [unit test](https://github.com/):

    // Doesn't need unit tests
    init() {
    	const item = document.querySelector( '[data-js]' );
    	item.innerHTML = addDashes( item.innerHTML );
    }
    
    // Needs unit tests
    function addDashes( str ) {
    	return str.trim().replace(/[,\s]+/g, '-');
    }

### [](https://github.com/telegraph/coding-standards/wiki/JavaScript#arrays)Arrays

Use literal syntax for creation:

    // Bad
    const foo = new Array();
    
    // Good
    const foo = [];

### Classes

Classes are encouraged and should be structured like so:

    /**
     * A description as to what the class does
     * @param {string} foo - what the parameter does
     * @example - example usage
     */
    class Foo {
    	constructor( params ) {
    		this.params = { ...{
    			showFoo: true,
    			fooSelector: '[data-foo]'
    		}, params };
    
    		this.doFoo();
    	}
    
    	/**
     * Method description
     * @param {Boolean} show - are we displaying foo
     * @return {Boolean}
     */
    	doFoo ( show ) {
    		
    	}
    }
    
    // Use pubsub to instantiate
    (() => {
    	pubsub.subscribe({
    		topic: 'tmg.page.ready',
    		func: new Foo({
    			showFoo: false
    		})
    	});
    })();
    
    export default Foo;

## Frameworks/Libraries

-   Consultation with the frontend guild is required before introducing a framework or library
-   As a rule of thumb, JavaScript should remain vanilla. There are enough features in modern JavaScript to achieve most tasks.  [Polyfill.io](https://polyfill.io/v3/)  will take care of cross-browser support.
-   When introducing a framework or library consider first:
    -   The performance impact
    -   What dependencies it has
    -   How much of the code will be unused
    -   Could it be written by yourself

## Readability over micro-optimisations

Consider the readability of your code over minor performance gains:

    // Bad - too long
    const foo = ( this.hasLotsOfFoo() && this.hasLotsOfBar() ? this.getNameFromValue() : this.getDefaultName() );
    
    // Good - more readable
    const hasFooBar = ( this.hasLotsOfFoo() && this.hasLotsOfBar() );
    const foo = ( hasFooBar ? this.getNameFromValue() : this.getDefaultName() );
    
    // Bad - verbose for minor performance gain
    for (var i = 0, len = myArray.length; i < len; i++) {
    	doFoo( myArray[i] );
    }
    
    // Good - more readable
    myArray.forEach( item => {
    	doFoo( item );
    });