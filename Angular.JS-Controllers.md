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

The scope variables used in this project could be a Single Object or a List of Objects that may be populated through AJAX requests or is created through user input directly in the controller. Please place all scope variables at the top of the page with the following documentation:

```javascript
// SINGLE OBJECT or LIST: [Description of the Object]: AJAX Populated or Angular Construct or ng-[input_method] populated
```

The third part tells the user how the object is created. AJAX populated means the scope variable is used to store AJAX data. Ng-input means the object is created by the user input into a ng-input form. Angular Construct is used to designate intermediate angular variable created by functions.
