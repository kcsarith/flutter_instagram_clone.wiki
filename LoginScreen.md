The ```Static Route route``` returns a ```PageRouteBuilder()``` with a ```BlocProvider<LoginCubit>()``` that creates the ```LoginCubit()``` with an authRepository argument  ```context.read<AuthRepository>()``` and has the ```LoginScreen()``` itself as the child.

# LoginScreen Widget tree
* WillPopScope with an onWillPop returning false.
* ```GestureDetector``` that sets the ```FocusScope.of(context).onFocus()``` so we can close the onscreen keyboard when tapping outside.
  * ```BlockConsumer<LoginCubit, LoginState>()``` that listens for errors and display a dialog, and build the ```Scaffold``` with Form widgets.

# Cubit interaction
Instead of using a TextController to control the ```TextFormField()```, it uses the ```onChanged: (value) {}``` property and just return the emailedChange(value) of the context's LoginCubit. ```return context.read<LoginCubit>().emailChanged(value)```