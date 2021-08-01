The State and the Cubit both have a ```copyWith``` variable to not mutate it.

The Cubit takes in an AuthRepository so if we want to use it in context of our Cubit, it needs to be typed to the type ```Cubit<AuthRepository>```.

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
Has various ```stateChanged``` methods that emit the value passed in to change the state and also the status to ```State.initial()```
## Constructor
* AuthRepository