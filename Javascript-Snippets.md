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
