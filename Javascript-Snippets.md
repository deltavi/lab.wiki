## Save text on file
```js
window.open('data:text/csv;charset=utf-8,' + escape("my text"));
```

## Get $rootScope of AngularJs
```js          
var $rootScope = angular.element(document.body).injector().get('$rootScope');   
```

## Get all AngularJs scopes
```js  
function getScopes(root) {
    var scopes = [];

    function visit(scope) {
        scopes.push(scope);
    }
    function traverse(scope) {
        visit(scope);
        if (scope.$$nextSibling)
            traverse(scope.$$nextSibling);
        if (scope.$$childHead)
            traverse(scope.$$childHead);
    }

    traverse(root);
    return scopes;
}

var scopes = getScopes($rootScope);
```

## Get all AngularJs scopes filtered
```js  
function getScopes(root, filter) {
    var scopes = [];

    function visit(scope) {
        if (filter) {
            var keys = Object.keys(scope);
            if (keys.indexOf(filter) >= 0) {
                scopes.push(scope);
            }
        } else {
            scopes.push(scope);
        }
    }
    function traverse(scope) {
        visit(scope);
        if (scope.$$nextSibling)
            traverse(scope.$$nextSibling);
        if (scope.$$childHead)
            traverse(scope.$$childHead);
    }

    traverse(root);
    return scopes;
}

var scopes = getScopes($rootScope, '$id');
```

## Retrieving AngularJs scopes from the DOM.

**To examine the scope in the debugger:**
* Right click on the element of interest in your browser and select 'inspect element'. You should see the browser debugger with the element you clicked on highlighted.
* The debugger allows you to access the currently selected element in the console as $0 variable.
* To retrieve the associated scope in console execute: angular.element($0).scope()


## Add script to page
``` js
function addScript() {
  var script = document.createElement("script");
  // Add script content
  script.innerHTML = 'console.info("$rootScope", angular.element(document.body).injector().get("$rootScope"));';
  // Append
  document.head.appendChild(script);
}
```