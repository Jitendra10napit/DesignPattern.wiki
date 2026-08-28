This section will cover the approach to be taken for IP Vue 3 upgrade.
Step 1:
Vue 2.7 Upgrade - First migration step
At this moment, the first goal should be to get the IP to Vue 2.7. This will bring forward compatibility as some of Vue 3 features are backported and enable developers to start using some of Vue 3 features. 
https://v2.vuejs.org/v2/guide/migration-vue-2-7.html
- Drop vuex-class

- alternative to emit

- $nextTick to nextTick

- upgrade webpack - already done as part of npm upgrade


 
Step 2:
Pending Activity - Important activity to be completed
- List down all packages/third party packages from packages.json and validate its compatibility with Vue 3/2.7
- Check for compatibility of unsupported controls e.g. vue-select, ag-grid, etc.


 
Step 3:
Vue 3 Upgrade


- Shared component library upgrade using Vite. We do not need rollup now.


- Vee-validate to version 4


- Vue instances/ apps are now created with createApp()
https://v3-migration.vuejs.org/breaking-changes/global-api.html
In main.ts there is new constructor initiator is present as "new Vue" which no longer works with Vue 3. It needs to be replaced with Vue.CreateApp()
Since the existing code is using .mount ($mount('#app')) to mount the app which is supported in Vue 3 so that should work.
 
- "data" now must always be method and data is no more an object
Always use data() as a method instead of object and it must return a value in Options API.
 
- Components, directives & third party modules are registered on "app" instead of vue global object
Vue.use
Is no longer supported and instead register on app
 
const app = createApp(App);
app.use(i18n);
 
 

- Vue router: Router is now created with createRouter()
The new way of registering routes
 
{
    path: '/evidenceproduction',
    name: 'evidenceproduction',
    component: () => import('../views/EvidenceProductionView.vue'),
    meta: { requiresAuth: true }
}
 
- Vuex: Store is now created with createStore()
Vue 2
new Vuex.Store
 
Vue 3
const store = createStore
 
- Class Components
Portals should no longer use this approach, and should follow composition API for new components
Vue Class component and typescript decorators are depreciated in Vue 3. It will be a big task to replace the existing components. Team should use https://facing-dev.github.io/vue-facing-decorator/#/?id=information to make them work and a tech debt item should be created to replace them later.
For new component composition API should be used.
 
- Storybook
Version 6 to version 7 upgrade
Migration to Vue 2.7 — Vue.js
Vue.js - The Progressive JavaScript Framework
 