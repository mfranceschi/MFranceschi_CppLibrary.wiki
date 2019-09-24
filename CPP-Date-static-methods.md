In this section I will explain everything about all static functions and constants available by using the Date class, **except for the functions that affect class instances**.

# General tools
## Check for leap years
```c++
static constexpr bool IsLeapYear(int year) noexcept;
```
Call this function to check if some year is a leap year. For example : 
```
std::cout << std::boolalpha << Date::IsLeapYear(1900) << std::endl; // Outputs false : year 1900 is not a leap year.
```

## Get number of days in month
```c++
static int DaysInMonth(int month, int year = 0) noexcept;
```
This function returns the number of days in the given month. For example: `Date::DaysInMonth(Date::MARCH)` returns 31 because there are 31 days during the month of March. The optional **year** argument is only used if the given month is `Date::FEBRUARY`.
The function returns zero if the given integer is not a valid month.

## Get the current time
```c++
static Date Now();
static inline time_t Now_Timestamp(); 
```
Each of these function have to do a syscall. `Now()` returns a `Date` instance, while `Now_Timestamp()` just calls the C library as `time(NULL)`. If all you need is a Unix timestamp, prefer the second method as it makes far less calculations.

## Call "ctime" functions
```c++
static bool Localtime(const time_t& src, struct tm& dest);
static bool Gmtime(const time_t& src, struct tm& dest);
```
These function are just convenience wrappers for using thread-safe versions of `localtime`: `localtime_s` or `localtime_r` depending on your implementation (same for `gmtime`). Like this, you should not have to worry for the right function to call if your application shall work on several platforms.

## Get the local timezone deviation
```c++
static long Timezone();
```
It returns the number of seconds between your computer local clock and UTC clock.

# Input validators
You can also use the following methods to validate user input for example. They are very fast to run and just return whether the given value is acceptable or not. Their signature is as follows:
```C++
static constexpr bool ValidateX(int) noexcept;
```
with `X` being "Seconds", "Minutes", "Hours", "Days", "Months".

They perform very simple arithmetic comparisons to determine whether the given value is in the right range. Some notes:
* `ValidateDays` needs an additional parameter "*month*" because months have several lengths.
* `ValidateSeconds` also accepts `60` as a valid input because there is no way to check for leap seconds without calling mktime (a long-to-run method). Thus, if you put "60" for "seconds" in an instance, you may experience surprises if it is not supposed valid. [Check for leap seconds for more informations.](https://en.wikipedia.org/w/index.php?title=Leap_second&oldid=915864339)
* These functions are often used internally to validate inputs for a class instance. Don't worry about the fact that the function is called twice, it is very fast.

# Constants
## Verbose integers
For convenience coding and more user-friendly source code, I have defined constants like the following for all **month names**, **week days** and **DST flags**. I highly recommend you to use these words instead of their respective values.
* Month names: JANUARY, FEBRUARY, MARCH, APRIL, MAY, JUNE, JULY, AUGUST, SEPTEMBER, OCTOBER, NOVEMBER, DECEMBER.
* Week days: MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY.
* DST flags: DST_UNKNOWN, DST_OFF, DST_ON.
```c++
constexpr static int SUNDAY = 0;
```

## Precomputed values
There are also two pre-computed values (normally at compile time): 
```c++
constexpr static int NBR_SECONDS_IN_DAY = 24 * 60 * 60;
const static int MAX_YEAR; /* definition in .cpp */
```
`MAX_YEAR` is the maximal year that you can represent on this computer. Basically it is the minimal value between the maximum number of years that a `time_t` can represent, and the maximal value that an `int` type can hold (because the year is internally stored as an int). It is normally computed at compile time but it may depend on your implementation.

## Microseconds tools
The following values are only relevant if the microsecond enabling macro is active; otherwise they are not defined.
```c++
constexpr static MicroSeconds MS_MAX = /* 1M */;
constexpr static char NO_MS = 0;
```
The `MS_MAX` value is one unit above the max allowed Microseconds value; i.e. any MicroSeconds value must be < MS_MAX.
The `NO_MS` value is to be used to ask the `Date::operator std::string` instance method not to represent microseconds.