AngularController 用于改进 Angular1 编码体验，开启 ESNext 使用新模式。

示例：

 ```html
<div ng-app="App">
  <div ng-controller="AppController">
    {{sayHello()}}
  </div>
</div>
```

```javascript
import angular from 'angular'
import {AngularController, inject} from 'AngularController'

@inject('$scope')
class AppController extends AngularController {
  static NAME = 'AppController'
  $onState () {
      return {
          name: 'world'
      }
  }
  sayHello () {
      return 'Hello ' + this.name + '!'
  }
}

angular.module('App', []).controller(AppController.NAME, AppController)
```