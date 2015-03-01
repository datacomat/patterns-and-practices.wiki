```
<!doctype html>
<html>
  <head>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.3/angular.min.js"></script>
  </head>
  <body ng-app="appTest"
  
  ng-init="countries=[{locale:'en-US',name:'United States'},
                {locale:'en-GB',name:'United Kingdom'},
                {locale:'en-FR',name:'France'}]"
  >
    
    <div>
      <label>Name:</label>
      <input type="text" name="name" ng-model="nameModel" placeholder="Enter a name here">
      <hr>
      <h1>Hello {{nameModel}}!</h1>
      <p>Hello <span ng-bind="nameModel"></span>!</p>
    </div> 
    <div ng-controller="appController" >
        <h2>subject.title.name {{subject.title.name}} to the world of Tutorialspoint!</h2>
        <h2>first country {{countries[0].name}} to the world of Tutorialspoint!</h2>
        <h2>list of countries</h2>
        <ol>
            <li ng-repeat="country in countries">
                {{country.name + '=>' + country.locale}}
            </li>
        </ol>
          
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
