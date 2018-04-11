![Protodate Logo](https://i.imgur.com/rwU5zSL.png)

## Contents

 - [Constants](#constants)
   - [`Date.MONTHS`](#datemonths)
   - [`Date.DAYS`](#datedays)
   - [`Date.PROTODATE_VERSION`](#dateprotodateversion)
   - [`Date.MILLISECOND`](#datemillisecond)
   - [`Date.SECOND`](#datesecond)
   - [`Date.MINUTE`](#dateminute)
   - [`Date.HOUR`](#datehour)
   - [`Date.DAY`](#dateday)
   - [`Date.YEAR`](#dateyear)
   - [`Date.TIME_FORMATS`](#datetimeformats)
   - [`Date.DATE_FORMATS`](#datedateformats)
 - [Instance Methods](#instance-methods)
   - [`new Date().format(formatStr)`](#new-dateformatformatstr)
   - [`new Date().elapsedSince(date)`](#new-dateelapsedsincedate)
   - [`new Date().minus(quantity, period)`](#new-dateminusquantity-period)
   - [`new Date().plus(quantity, period)`](#new-dateplusquantity-period)
 - [Static Methods](#static-methods)
   - [`Date.parse(dateStr[, formatStr])`](#dateparsedatestr-formatstr)
   - [`Date.guessFormat(dateStr)`](#dateguessformatdatestr)
   - [`Date.parse(dateStr[, formatStr])`](#dateparsedatestr-formatstr)
   - [`Date.isDate(date)`](#dateisdatedate)
   - [`Date.validateFormat(dateStr, formatStr)`](#datevalidateformatdatestr-formatstr)
 - [Formatting Reference](#formatting-reference)

## Constants

### `Date.MONTHS`

An array of Month Names (January - December).

### `Date.DAYS`

An array of day names (Sunday - Saturday).

### `Date.PROTODATE_VERSION`

The current version of Protodate (eg. '1.1.1').

### `Date.MILLISECOND`

Number 1 - represents a millisecond.

### `Date.SECOND`

Number 1000 - represents a second.

### `Date.MINUTE`

Number 60000 - represents a minute.

### `Date.HOUR`

Number 3600000 - represents an hour.

### `Date.DAY`

Number 86400000 - represents a day.

### `Date.YEAR`

Number 31536000000 - represents a year.

## Instance Methods

### `new Date().format(formatStr)`

 - Format a date as a readable string.
 - @param {string} formatStr - A string to dictate how to format the date.
 - @returns {string|false} - The formatted date string or false if the instance is not a valid date.

### `new Date().elapsedSince(date)`

 - Get the elapsed time between the instance date and the date given.
 - @param {Date} date - A starting or ending Date.
 - @returns {object} elapsed - The returned object contains 6 numeric properties and 2 methods:
   - elapsed.y {number} number of years elapsed between the two Dates.
   - elapsed.d {number} number of days elapsed between the two dates (after calculating years).
   - elapsed.h {number} number of hours elapsed between the two dates (after calculating days).
   - elapsed.m {number} number of months elapsed between the two dates (after calculating hours).
   - elapsed.s {number} number of seconds elapsed between the two dates (after calculating minutes).
   - elapsed.ms {number} number of milliseconds elapsed between the two dates (after calculating seconds).
   - elapsed.verbose {function} returns a verbose English string (eg. '3 years, 1 hour, and 42 seconds').
   - elapsed.clock {function} returns string displaying the elapsed time in hours, minutes, seconds and milliseconds (eg. '3:12:34.234').

### `new Date().plus(quantity, period)`

 - Add a certain amount of time to the Date instance.
 - @param {number} quantity - The number of `period`s to add.
 - @param {number} period - Any of the Date period constants (eg. `Date.DAY` or `Date.YEAR`).
 - @returns {Date} - Mutates the date and returns itself.
 - @example - `new Date().plus(3, Date.MINUTE).plus(30, Date.SECONDS)` creates a Date instance 3 minutes and 30 seconds in the future.

### `new Date().minus(quantity, period)`

 - Subtract a certain amount of time from the Date instance.
 - @param {number} quantity - The number of `period`s to subtract.
 - @param {number} period - Any of the Date period constants (eg. `Date.DAY` or `Date.YEAR`).
 - @returns {Date} - Mutates the date and returns itself.
 - @example - `new Date().minus(3, Date.MINUTE).minus(30, Date.SECONDS)` creates a Date instance 3 minutes and 30 seconds in the past.

## Static Methods

### `Date.parse(dateStr[, formatStr])`

 - Parse a Date string and return a Date object.
 - @param {string} dateStr - The date string to parse (eg. 'January 3rd 2034' or '2034/01/03 23:00').
 - @param {string} formatStr - A format string explaining the format the date string is in. This parameter is optional, parse will attempt to guess the format if not provided but it's faster if the format is known.
 - @returns {Date|false} - The parsed Date object or false if either parameter is nonsense.

### `Date.guessFormat(dateStr)`

 - Guess the format string used for a given date string.
 - @param {string} dateStr - The date string to guess the format of.
 - @returns {string|false} - The probable format string or false if the input is nonsense.

### `Date.isDate(date)`

 - Validate a date object.
 - @param {any} date - The object to test.
 - @returns {boolean} - true if the object is a valid Date instance, else false.

### `Date.validateFormat(dateStr, formatStr)`

 - Validate a date string against a format string.
 - @param {string} - The date string to test.
 - @param {string} - The format string to test the date string against.
 - @returns {boolean} - True if the date string matches the format string else false.

## Formatting Reference

Each character represents part of a date format string. Characters listed as *Parsable* are understood by the `parse` method. All other characters, as well as characters escaped with a `\` in the format string will be printed as-is.

| format character  | Description | Example returned values | Parsable |
| ------------- | ------------- | -------------- | -------------- |
| **Day**  | **--**  | **--** | **--** |
| *d*  | Day of the month, 2 digits with leading zeros | 01 to 31 | ✔ |
| *D* | A textual representation of a day, three letters  | Mon through Sun | ✔ |
| *j* | Day of the month without leading zeros | 1 to 31 | ✔ |
| *l* (lowercase 'L') | A full textual representation of the day of the week | Sunday through Saturday | ✔ |
| *N* |	ISO-8601 numeric representation of the day of the week | 1 (for Monday) through 7 (for Sunday) | ✕ |
| *S* | English ordinal suffix for the day of the month, 2 characters | st, nd, rd or th. Works well with j | ✔ |
| *w*  | Numeric representation of the day of the week | 0 (for Sunday) through 6 (for Saturday) | ✕ |
| *z* | The day of the year (starting from 0) | 0 through 365 |
| **Week** | **--** | **--** | **--** |
| *W* | ISO-8601 week number of year, weeks starting on Monday | Example: 42 (the 42nd week in the year) | ✕ |
| **Month** | **--** | **--** | **--** |
| *F* | A full textual representation of a month, such as January or March | January through December | ✔ |
| *m* | Numeric representation of a month, with leading zeros | 01 through 12 | ✔ |
| *M* | A short textual representation of a month, three letters | Jan through Dec | ✔ |
| *n* | Numeric representation of a month, without leading zeros | 1 through 12 | ✔ |
| *t* | Number of days in the given month | 28 through 31 | ✕ |
| **Year** | **--** | **--** | **--** |
| *L* | Whether it's a leap year | 1 if it is a leap year, 0 otherwise. | ✕ |
| *o* | ISO-8601 week-numbering year. This has the same value as Y, except that if the ISO week number (W) belongs to the previous or next year, that year is used instead. | Examples: 1999 or 2003 | ✕ |
| *Y* | A full numeric representation of a year, 4 digits | Examples: 1999 or 2003 | ✔ |
| *y* | A two digit representation of a year | Examples: 99 or 03 | ✔ |
| **Time** | **--** | **--** | **--** |
| *a* | Lowercase Ante meridiem and Post meridiem | am or pm | ✔ |
| *A* | Uppercase Ante meridiem and Post meridiem | AM or PM | ✔ |
| *B* | Swatch Internet time | 000 through 999 | ✕ |
| *g* | 12-hour format of an hour without leading zeros | 1 through 12 | ✔ |
| *G* | 24-hour format of an hour without leading zeros | 0 through 23 | ✔ |
| *h* | 12-hour format of an hour with leading zeros | 01 through 12 | ✔ |
| *H* | 24-hour format of an hour with leading zeros | 00 through 23 | ✔ |
| *i* | Minutes with leading zeros | 00 to 59 | ✔ |
| *s* | Seconds, with leading zeros | 00 through 59 | ✔ |
| *v* | Milliseconds with leading zeros - 3 Digits. | Example: 654 | ✔ |
| **Timezone** | **--** | **--** | **--** |
| *Z* | Timezone offset in seconds. The offset for timezones west of UTC is always negative, and for those east of UTC is always positive. | -1.1.15 through 1.1.15 | ✕ |
| **Full Date/Time** | **--** | **--** | **--** |
| *c* | ISO 8601 date | 1.1.15T1.1.15.990Z | ✕ |
| *U* | Seconds since the Unix Epoch (January 1.1.15:00:00 GMT) | 1.1.15 | ✕ |
