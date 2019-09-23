In this section I will explain everything about all static methods and constants available by using the Date method, **except for the methods that affect class instances**.

# General tools

# Input validators
You can also use the following methods to validate user input for example. They are very fast to run and just return whether the given value is acceptable or not. Their signature is as follows:
```{C++}
static constexpr bool ValidateX(int) noexcept;
```
with `X` being "Seconds", "Minutes", "Hours", "Days", "Months".

They perform very simple arithmetic comparisons to determine whether the given value is in the right range. Some notes:
* `ValidateDays` needs an additional parameter "*month*" because months have several lengths.
* `ValidateSeconds` also accepts `60` as a valid input because there is no way to check for leap seconds without calling mktime (a long-to-run method). Thus, if you put "60" for "seconds" in an instance, you may experience surprises if it is not supposed valid. [Check for leap seconds for more informations.](https://en.wikipedia.org/w/index.php?title=Leap_second&oldid=915864339)
* These functions are often used internally to validate inputs for a class instance. Don't worry about the fact that the function is called twice, it is very fast.