The app was developed to dynamically set the navigation based on [layout type](https://github.com/auronvila/mantine-template/wiki/Getting-started#layouttype) that you choose. It may seem confusing at first but I will provide examples on how the navigation is set based on the sidebar or layout that you choose.

Let's start by explaining the file:

```TypeScript
const navigationConfig: NavigationTree[] = [
  {
    key: 'dashboard',
    path: 'dashboard',
    title: 'Dashboard',
    translateKey: 'nav.dashboard',
    icon: IconDashboard,
    authority: [],
    subMenu: []
  },
];
```

_**key**_: needs to be the same key you provided in the [route configuration](https://github.com/auronvila/mantine-template/wiki/Route-configuration) to match the route route and the navigation.

_**path**_: the path user will be sent when it clicks the button.

_**title**_: title of the navigation.

_**translateKey**_: the app suports internationalization so this key will be the key that you will use for different languages for more information check ou the [internationalization page](https://github.com/auronvila/mantine-template/wiki/Internationalization).

_**icon**_: the icon that will be displayed in the sideBar.

_**authority**_: the authority of the users that can access to this navigation button (if you leave it blank it will be seen by anyone), it is not tested I will be testing and updating the documentation.

_**subMenu**_: is a way to use the [nav links group](https://ui.mantine.dev/component/navbar-links-group/) in the _**SimpleSideBar**_, define the sub links in the _**DeckedSideBar**_, do not have any impact in the _**CollapsedSideBar**_. You can find more information and examples about each sidebar and its details below.


## SimpleLayout
