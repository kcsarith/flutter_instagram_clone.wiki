This file is the entry way to the app. It contains a ```void main() async {}``` function that initializes Firebase and a StatelessWidget that is run by it.


# main() async {} function
* WidgetsFlutterBinding.ensureInitialized();
* await Firebase.initializeApp();
* runApp(MyApp)

# MyApp StatelessWidget
## Widget tree
* MultiRepositoryProvider
  * MultiBlocProvider
    * MaterialApp

### MultiRepositoryProvider properties

## MultiBlocProvider properties

### MaterialApp properties
