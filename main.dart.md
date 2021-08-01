This file is the entry way to the app. It contains a ```void main() async {}``` function that initializes Firebase and a StatelessWidget that is run by it.


# main() async function
In order for the app to await initialization before it continues, it must have ```WidgetsFlutterBinding.ensureInitialized();```

```await Firebase.initializeApp();``` is there to initialize Firebase.

```runApp(MyApp)``` is the root of the entire widget tree.

# MyApp StatelessWidget
## Widget tree
* MultiRepositoryProvider()
  * MultiBlocProvider()
    * MaterialApp()

### MultiRepositoryProvider properties
* providers: [RepositoryProvider<AuthRepository>(create: (_) => AuthRepository())]
* child: MultiBlocProvider()

### MultiBlocProvider properties
* providers: [BlocProvider<AuthBloc>(create: (context) {return AuthBloc(authRepository: context.read());})]
* child: MaterialApp()
### MaterialApp properties
* title:
* showDebugCheckedModeBanner:
* theme:
* onGenerateRoute:
* initialRoute: