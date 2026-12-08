# Input

```JS
<input type="hidden" />

type="radio"
type="text"
type="number"
type="time"
type="submit"
type="password"
type="tel"
type="url"
type="week"
type="range"
type="button"
type="search"
type="reset"
type="email"
type="month"
type="checkbox"
type="date"
type="datetime-local"
type="file"
type="image"
type="color"
```

# Front-end validation

using HTML attributes like required, minLength, maxLength, pattern, type="email" is already frontend validation.

```JS
//Example:
<input
  type="email"
  required
/>

//or:
<input
  type="password"
  required
  minLength={6}
/>

//This is called native browser validation.

---------------------------------

//Example with multiple validations:

<form>
  <input
    type="text"
    placeholder="Username"
    required
    minLength={3}
    maxLength={20}
  />

  <input
    type="email"
    placeholder="Email"
    required
  />

  <input
    type="password"
    placeholder="Password"
    required
    minLength={6}
  />

   <button type="submit">
    Submit
  </button>
</form>
```

## Common native validations:

```JS
Attribute              Purpose

required             Field cannot be empty
minLength            Minimum characters
maxLength            Maximum characters
pattern              Regex validation
type="email"         Email validation
type="number"        Number validation
min / max            Number range
step                 Number increments

//Example regex:
<input
  pattern="^[A-Za-z]+$"
  required
/>

//Only letters allowed.
```

```JS
//But native validation has limitations:

// ❌ Hard to customize messages
// ❌ Difficult for complex forms
// ❌ No easy cross-field validation
// ❌ Browser validation UI differs
// ❌ Not ideal for enterprise apps

//Example:
// -confirm password
// -async username check
// -conditional fields
// -dynamic forms

// These are much easier with libraries.
```
