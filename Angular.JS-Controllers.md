The structure of the an Angular.JS Controller is setup as such:

### 1. Function Declaration

```javascript
angular.module('dcsupp').controller('newctrl',
    ['$scope','$stateParams', ($scope, $stateParams) ->
```

The header of the file is used for controller declaration. Please declare all dependency injections using Inline Array Notation. The hosting server on Heroku and CDF use uglifier which will Implicit Inline Notation.

### 2. Scope Variable Declaration

```javascript
//   SINGLE OBJECT: Selected Category: AJAX populated
$scope.attribute_subcategory = []
//   LIST: Merge List of $scope.subcategories and $scope.attribute_subcategory: Angular Construct
$scope.merged_category = []
//   MODEL: ng-input model used by users to input describe attributes: ng-input populated
$scope.edit =
    input_number: null
    input_date: new Date()
```
