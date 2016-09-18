资源：

* [主页](http://vuejs.org/) | [中文主页](http://cn.vuejs.org/)
* [Vue.js 专业中文社区](http://www.vue-js.com/)
* [★][Vue Components](https://vuecomponents.com/)
  - [vue-admin]()
  - [vue-table](https://github.com/ratiw/vue-table)
* [[vue-loader]]
* [[vue-router]]
* [[vuex]]
* [[vue-resource]]
* [ES6的模块化](http://es6.ruanyifeng.com/#docs/module)
* [Learn ES2015](https://babeljs.io/docs/learn-es2015/)
* [ECMAScript 6](https://github.com/lukehoban/es6features)

TIPS：

    <!-- binding an object of attributes -->
    <div v-bind="{ id: someProp, 'other-attr': otherProp }"></div>

    // v-ref
    <comp v-ref:child></comp>

    // access from parent:
    this.$refs.child

    // Dynamic Components
    <component :is="componentId"></component>

其他：

    import {firstName, lastName, year} from './profile';

    export var year = 1958;

    var firstName = 'Michael';
    var lastName = 'Jackson';

    export {firstName, lastName};

    export {
      v1 as streamV1,
      v2 as streamV2,
      v2 as streamLatestVersion
    };

    // export-default.js
    export default function () {
      console.log('foo');
    }

Vue.js 笔记

	is
	lazy | number | debounce
	track-by
	click.stop.prevent.capture.self
	keyup.enter.tab.delete.esc.space,up.down.left.right
	keyup.a.b.c...
	transitions
	.sync | .once
	$on | $emit | $dispatch | $broadcast
	v-ref
	slot
	vm.$nextTick() | Vue.nextTick()
	get | set | cache
	Vue.directive(id, definition)
	mixins

	自定义事件
	自定义指令
	编译作用域
	内容分发 API  slot
	动态组件 is
	异步组件

	var child = parent.$refs.profile

	nav | aside | article | section | header | hgroup | footer
