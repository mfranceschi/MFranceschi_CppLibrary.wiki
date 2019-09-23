In this section I will explain everything about all static methods and constants available by using the Date method, **except for the methods that affect class instances**.

# General tools
## Check for leap years
```
static constexpr bool IsLeapYear(int year) noexcept;
```
Call this function to check if some year is a leap year. For example : 
```
std::cout << std::boolalpha << Date::IsLeapYear(1900) << std::endl; // Outputs false : year 1900 is not a leap year.
```

## Get number of days in month
```
static int DaysInMonth(int month, int year = 0) noexcept;
```
This function returns the number of days in the given month. For example: `Date::DaysInMonth(Date::MARCH)` returns 31 because there are 31 days during the month of March. The optional **year** argument is only used if the given month is `Date::FEBRUARY`.
The function returns zero if the given integer is not a valid month.

## Get the current time
```
static Date Now();
static inline time_t Now_Timestamp(); 
```
Each of these function have to do a syscall. `Now()` returns a `Date` instance, while `Now_Timestamp()` just calls the C library as `time(NULL)`. If all you need is a Unix timestamp, prefer the second method as it makes far less calculations.

## Call "ctime" functions
```
static bool Localtime(const time_t& src, struct tm& dest);
static bool Gmtime(const time_t& src, struct tm& dest);
```
These function are just convenience wrappers for using thread-safe versions of `localtime`: `localtime_s` or `localtime_r` depending on your implementation (same for `gmtime`). Like this, you should not have to worry for the right function to call if your application shall work on several platforms.

## Get the local timezone deviation
```
static long Timezone();
```
It returns the number of seconds between your computer local clock and UTC clock.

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