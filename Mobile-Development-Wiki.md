# Code Structure

## common folder

| Name        | Description |
| ----------- | -------------- |
| apis        | http API definitions  |
| entities    | Data models |
| langs       | multi-language support         |
| middlewares | middleware components        |
| routes      | page route definitions           |
| services    | getx global services      |
| utils       | tool box           |
| values      | constant variables             |
| widgets     | common and reusable widgets      |

![code structure](https://github.com/Kurt-Yu/flutter_ducafecat_news_getx/blob/master/README/catalog.png)

# pages folder

![One-way data flow](https://github.com/Kurt-Yu/flutter_ducafecat_news_getx/blob/master/README/one-way-data-flow-04fe46332c1ccb3497ecb04b94e55b97.png)

Each page has the following files, based on the philosophy of redux, we divide the code into view/state/action and make our structure more readable and improves the modularity.

| Name            | Description |
| --------------- | -------- |
| bindings.dart   | data bindings |
| controller.dart | controller   |
| index.dart      | entrance of each page    |
| state.dart      | state variables     |
| view.dart       | view     |
| widgets         | widget components     |

## State Management

### `Bindings` automatically load and release

Suitable for named route

- Define `Bindings`

```dart
class SignInBinding implements Bindings {
  @override
  void dependencies() {
    Get.lazyPut<SignInController>(() => SignInController());
  }
}
```

- Define `Routes`

```dart
GetPage(
  name: AppRoutes.SIGN_IN,
  page: () => SignInPage(),
  binding: SignInBinding(),
),
```

- `Get.toNamed` automatically manage reactive data when page loaded

```sh
flutter: ** GOING TO ROUTE /home. isError: [false]
flutter: ** GOING TO ROUTE /count. isError: [false]
flutter: ** Instance "CountController" has been created. isError: [false]
flutter: ** Instance "CountController" has been initialized. isError: [false]
flutter: ** GOING TO ROUTE /count. isError: [false]
flutter: ** CLOSE TO ROUTE /count. isError: [false]
flutter: ** "CountController" onDelete() called. isError: [false]
flutter: ** "CountController" deleted from memory. isError: [false]
```

### `Get.put` `Get.find` manually manage reactive data

- `Get.put` Initialize

```dart
class StateDependencyPutFindView extends StatelessWidget {
  StateDependencyPutFindView({Key? key}) : super(key: key);

  final controller = Get.put<CountController>(CountController());
```

- `Get.find` usage

```dart
class NextPageView extends StatelessWidget {
  NextPageView({Key? key}) : super(key: key);

  final controller = Get.find<CountController>();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text("NextPage"),
      ),
      body: Center(
        child: Column(
          children: [
            GetX<CountController>(
              init: controller,
              initState: (_) {},
              builder: (_) {
                return Text('value -> ${_.count}');
              },
            ),
            Divider(),
          ],
        ),
      ),
    );
  }
}
```

## Route Design

Define page name, widgets, data bindings, middleware through `GetPage`

`lib/common/routes/pages.dart`

```dart
class AppRoutes {
  static const INITIAL = '/';
  static const SIGN_IN = '/sign_in';
  static const SIGN_UP = '/sign_up';
  static const NotFound = '/not_found';

  static const Application = '/application';
  static const Category = '/home';
}
```

`lib/common/routes/names.dart`

```dart
class AppPages {
  static const INITIAL = AppRoutes.INITIAL;
  static final RouteObserver<Route> observer = RouteObservers();
  static List<String> history = [];

  static final List<GetPage> routes = [
    // 免登陆
    GetPage(
      name: AppRoutes.INITIAL,
      page: () => WelcomePage(),
      binding: WelcomeBinding(),
      middlewares: [
        RouteWelcomeMiddleware(priority: 1),
      ],
    ),
    ...
```

## Middleware

### Authentication

By inheriting `GetMiddleware` and re-write `redirect` function, if user is not logged in, then redirect to login page

`lib/common/middlewares/router_auth.dart`

```dart
/// check if login required
class RouteAuthMiddleware extends GetMiddleware {
  // priority: the smaller number has higher priority
  @override
  int? priority = 0;

  RouteAuthMiddleware({required this.priority});

  @override
  RouteSettings? redirect(String? route) {
    if (UserStore.to.isLogin ||
        route == AppRoutes.SIGN_IN ||
        route == AppRoutes.SIGN_UP ||
        route == AppRoutes.INITIAL) {
      return null;
    } else {
      Future.delayed(
          Duration(seconds: 1), () => Get.snackbar("Notice", "Login expired, please login again"));
      return RouteSettings(name: AppRoutes.SIGN_IN);
    }
  }
}
```