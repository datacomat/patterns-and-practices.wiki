```
<!doctype html>
<html>
  <head>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.3/angular.min.js"></script>
  </head>
  <body ng-app="appTest"
  
  ng-init="quantity=6;
  countries=[
    {locale:'en-US',name:'United States'},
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
        <br><h2>subject.title.name {{subject.title.name}} </h2>
        <br><h2>subject.fullTitle {{subject.fullTitle()}} </h2>
        <br><h2>quantity in currency {{quantity | currency}} </h2>
        <br><h2>first country {{countries[0].name | uppercase}} </h2>
        <br>
        Enter country filter: <input type="text" ng-model="counterFilter">
        <h2>list of countries with filter</h2>
        <ol>
            <li ng-repeat="country in countries | filter: counterFilter | orderBy: name">
                {{country.name + '=>' + country.locale}}
            </li>
        </ol>
        <br>
        <h2>table of countries</h2>  
        <table>
            <tr>
                <th>name</th>
                <th>locale</th>
            </tr>
            <tr ng-repeat="country in countries | filter: counterFilter | orderBy: name">
                <td>{{country.name}}</td>
                <td>{{country.locale}}</td>
            </tr>
        </table>
      </div>
     <script>
         angular.module("appTest", [])
         .controller("appController", function($scope) {
            $scope.subject = {};
            $scope.subject.title = { name: 'unicorns' };
            $scope.subject.fullTitle = function()
            {
                return "full title" ;
            }
         });
      </script>
  </body>
</html>
