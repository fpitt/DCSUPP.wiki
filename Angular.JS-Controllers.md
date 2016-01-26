The structure of the an Angular.JS Controller is setup as such:

### 1. Function Declaration

```javascript
angular.module('dcsupp').controller('newctrl',
    ['$scope','$stateParams', ($scope, $stateParams) ->
```

The header of the file is used for controller declaration. *** It is important that we follow the Inline Array Notation for any Angular.JS declarations. 
