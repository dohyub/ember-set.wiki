
- app/routes/application.js
```import Route from '@ember/routing/route';
import { action } from 'ember-decorators/object';
import config from '프로젝트이름/config/environment';
import { service } from 'ember-decorators/service';

export default Route.extend({
  @action didTransition() {
    window.r = this;
    window.c = config
  }
});
```
- ember-cli-build.js 에 추가된 코드
```
babel: {
      plugins: [
        'transform-object-rest-spread'
      ]
    }
```
- package.json 설치된 에드온
`ember-decorators`
`@ember-decorators/babel-transforms` 위에꺼 설치되면 자동 설치
`@ember-decorators/auto-computed`
`babel-plugin-transform-object-rest-spread`
npm 으로 설치
`ember-firebase-service`
`ember-cloud-firestore-adapter`
`eslint-plugin-ember`
npm 설치
`emberfire-autoconfig`
ember install htkm/emberfire-autoconfig 로 설치
`ember install ember-firebase-sdk`