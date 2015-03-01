```
<!doctype html>
<html>
  <head>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.3/angular.min.js"></script>
  </head>
  <body ng-app="appTest">
    
    <div>
      <label>Name:</label>
      <input type="text" name="name" ng-model="nameModel" placeholder="Enter a name here">
      <hr>
      <h1>Hello {{nameModel}}!</h1>
      <p>Hello <span ng-bind="nameModel"></span>!</p>
    </div> 
    <div ng-controller="appController" >
         <h2>Welcome {{subject.title.name}} to the world of Tutorialspoint!</h2>
      </div>
     <script>
         angular.module("appTest", [])
         .controller("appController", function($scope) {
            $scope.subject = {};
            $scope.subject.title = { name: 'unicorns' };
         });
      </script>
  </body>
</html>
