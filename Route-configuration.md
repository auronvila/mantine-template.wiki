The app uses [React Router](https://reactrouter.com/en/main) for navigation. 

_****/src/configs/routes.config/authRoute.tsx****_ (file containing public routes)

The routes that will be specified in the _**authRoute.tsx**_ will only be accessed by **_unAuthenticated_** users.

```Typescript
const authRoute: Routes = [
  {
    key: 'signIn',
    path: `/sign-in`,
    component: lazy(() => import('@/pages/auth/SignIn')),
    authority: []
  },
]
```
***
_****/src/configs/routes.config/routes.config.ts****_ (file containing private routes)

The routes that will be specified in the _**routes.config.ts**_ will only be accessed by **_authenticated_** users only.

```Typescript
const authRoute: Routes = [
  {
    key: 'dashboard',
    path: '/dashboard',
    component: lazy(() => import('@/pages/Dashboard')),
    authority: []
  },
]
```
***
_**key**_: is the specified route's key.

_**path**_: the path that is responsible for rendering the component.

**_component_**: the component that will get rendered when the user accesses the specified route.

_**authority**_: The roles that will have access to this route(if you leave it as a blank array it will be accessed by anyone). I am currently 
 developing a role based backend and when I finish testing I will provide role based examples too.

