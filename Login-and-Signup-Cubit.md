The State and the Cubit both have a ```copyWith``` variable to not mutate it.

# State
Has an enum placed on the global scope called ```Status```, which is used as a constructor for the State.
1. initial
2. submitting
3. success
4. error

## Constructor
* ```String username```
* ```String email```
* ```String password```
* ```SignupStatus status```
* ```Failure failure```

## Variables
* ```bool get isValid``` returns true or false based on ```(username.isNotEmpty && email.isNotEmpty && password.isNotEmpty ||
          status == Status.submitting)```

# Cubit
Has various ```stateChanged``` methods that emit the value passed in to change the state and also the status to ```State.initial()```.

The Cubit takes in an AuthRepository so if we want to use it in context of our Cubit, it needs to be typed to the type ```Cubit<AuthRepository>```.

## Methods
Since these Cubits extend State, they can use the ```state.copyWith``` despite only having the AuthRepository as the constructor and no state.
* usernameChanged(String value){emit(state.copyWith(username: value, status: Status.initial))}
* emailChanged(String value){emit(state.copyWith(email: value, status: Status.initial))}
* passwordChanged(String value){emit(state.copyWith(password: value, status: Status.initial))}
## Constructor
* AuthRepository