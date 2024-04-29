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

_**translateKey**_: the app suports internationalization so this key will be the key that you will use for different languages, for more information check ou the [internationalization page](https://github.com/auronvila/mantine-template/wiki/Internationalization).

_**icon**_: the icon that will be displayed in the sideBar.

_**authority**_: the authority of the users that can access to this navigation button (if you leave it blank it will be seen by anyone), it is not tested I will be testing and updating the documentation.

_**subMenu**_: is a way to use the [nav links group](https://ui.mantine.dev/component/navbar-links-group/) in the _**SimpleSideBar**_, define the sub links in the _**DeckedSideBar**_, do not have any impact in the _**CollapsedSideBar**_. You can find more information and examples about each sidebar and its details below.


## SimpleSideBar

If you will use the SimpleSideBar or Simplelayout these are the things that you can create using the _**navigationConfig**_. When you add objects in the navigationConfig they will be translated to sideNav buttons.

```Typescript
const navigationConfig: NavigationTree[] = [
  {
    key: 'dashboard',
    path: 'dashboard',
    title: 'nav.dashboard',
    translateKey: 'nav.dashboard',
    icon: IconDashboard,
    authority: [],
    subMenu: []
  },
  {
    key: 'users',
    path: 'users',
    title: 'Users',
    translateKey: '',
    icon: IconUser,
    authority: [],
    subMenu: [
    ]
  },
];

```

For example this object above gives us this output in the app:

![simple side bar image](https://raw.githubusercontent.com/auronvila/mantine-template/main/public/navigationExamples/SimpleSideBar.png?token=GHSAT0AAAAAACN42ZOOHWJOTPTTEB2PE4KQZRPRETQ)

But if you define a submenu it will use the [nav links group](https://ui.mantine.dev/component/navbar-links-group/) automatically. For example if you define a subMenu:

```Typescript
const navigationConfig: NavigationTree[] = [
  {
    key: 'dashboard',
    path: '/dashboard',
    title: 'Dashboard',
    translateKey: '',
    icon: IconDashboard,
    authority: [],
    subMenu: [
      {
        key: 'users',
        path: '/users',
        title: 'Users',
        translateKey: '',
      },
    ]
  },
];
``` 

The output will be like this:

![side nav image](https://raw.githubusercontent.com/auronvila/mantine-template/main/public/navigationExamples/SimpleSideBar1.png?token=GHSAT0AAAAAACN42ZOPDAVP6V5W6AECJSYAZRPRFCQ)

_<u>**Note:** When you define the `subMenu`, the `dropDown` in this case, `Dashboard`, will serve just as a dropdown and not a routing button. In this case, if we want to use the `subMenu`, the path in the parent element can be ignored because it will not be clickable.</u>_

_**Caution**_: Do not skip the `/` in the path or the active css styles will not be applied.
***

## DeckedSideBar

![deckedSideBar image](https://raw.githubusercontent.com/auronvila/mantine-template/main/public/navigationExamples/DeckedSideBarImage.png?token=GHSAT0AAAAAACN42ZOPM2BEOXVJIIH6HCTWZRPRKJA)

![decked side bar img code](https://raw.githubusercontent.com/auronvila/mantine-template/main/public/navigationExamples/DeckedSideBarImage1.png?token=GHSAT0AAAAAACN42ZOO3P7RL6CQW6XWNZQEZRPRQRQ)

The navigation for DeckedSideBar is divided in two routes the main links will be the ones who get displayed in icons and the subLinks can be one or a list will be displayed according to its mainLink or parent.

_**Caution**_: Please add the navigation according to the picture above and be careful in `/` character, if you are having issues with active link not being active when you are in the route that should be active you have probably something wrong with your `/` placement, in the mainLink you _**need to specify**_ the '/' in the subLink you _**do not need**_ to specify the `/`.

***
## CollapsedSideBar

![collapsed side bar img](https://raw.githubusercontent.com/auronvila/mantine-template/main/public/navigationExamples/CollapsedSideBar.png?token=GHSAT0AAAAAACN42ZOOQFDMRUIWDRYV2XAAZRPR3NQ)

To achive the navigation of the image above you need to have a navigationConfig like this:

```Typescript
const navigationConfig: NavigationTree[] = [
  {
    key: 'dashboard',
    path: 'dashboard',
    title: 'Dashboard',
    translateKey: '',
    icon: IconDashboard,
    authority: [],
    subMenu: []
  },
  {
    key: 'users',
    path: 'users',
    title: 'Users',
    translateKey: '',
    icon: IconUser,
    authority: [],
    subMenu: []
  },
];

```

_<u>**Note:** In CollapsedSideBar you _**cannot**_ use the nav links group and the subMenu is ignored.</u>_

