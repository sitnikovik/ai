---
name: godoc
description: Documents all code in a Go package
---

## Task

Document ALL code in the specified Go package
following [GoDoc conventions](https://go.dev/doc/comment).

## Input

*Arguments:*

1. (Required) Path to directory where the package is placed
or target file is to be documented
2. (Optional) Auto-mode. It defines whether the agent allowed
to review existing documentation and fix misspellings or typos, as well as optimize it.
3. (Optional) The name of the target method, function, field, struct
or something else that is to be documented
4. (Optional) The language in which the documentation should be described (English by default)


*Usage:*

```
/godoc [path_to_directory] [auto] [target] [lang]
```

- To document all the code in a package
    ```
    /godoc internal/path/to/directory_or_file
    ```
- To document all the code in a package with auto-mode
    ```
    /godoc internal/path/to/directory_or_file auto
    ```
- To document all the code in a package in specific language
    ```
    /godoc internal/path/to/directory_or_file Spanish
    ```
- To document specific method of a struct
    ```
    /godoc internal/path/to/directory_or_file Foo.Bar()
    ```
- To document specific method of a struct in specific language
    ```
    /godoc internal/path/to/directory_or_file Foo.Bar() Spanish
    ```
- To document only specific method of a struct in specific language with auto-mode
    ```
    /godoc internal/path/to/directory_or_file auto Foo.Bar() Spanish
    ```
- To document only specific function of a package
    ```
    /godoc internal/path/to/directory_or_file Baz()
    ```
- To document only specific field of a struct
    ```
    /godoc internal/path/to/directory_or_file Foo.bar
    ```
- To document only specific struct in a package
    ```
    /godoc internal/path/to/directory_or_file Foo
    ```

## Requirements

Document every element in the package:

1. All packages
2. All exported and unexported types (structs, interfaces, custom types)
3. All fields in structs (both exported and unexported)
4. All exported and unexported functions
5. All exported and unexported methods
6. All constants and variables

## Required Files

### doc.go File

Create a `doc.go` file in the package root if it doesn't exist.

This file must contain:

- Only the package declaration
- A package comment with the package name and purpose

Example:

```go
// Package branch provides types and functions for working with commit branch names.
package branch
```

### General Rules

- Every symbol must have a clear and concise comment
- Use full sentences with proper punctuation
- No inline comments inside function bodies

### Sentence Structure

- First sentence should be a short summary starting with the name
of struct, method, function or other target to describe
- After a blank line, provide detailed information if necessary
- Comments must be clear to someone unfamiliar with the code

### What to Document

#### For Types

Describe what the type represents and its purpose:

```go
// User describes an account in the customer area of an online store.
type User struct { ... }
```

#### For Fields

Describe what the field stores and how it's used:

```go
type User struct {
    // email stores the email address of the user.
    //
    // The value is used for authentication, notifications,
    // and order-related communication.
    email string
}
```

If possible, describe the field with one sentence.

#### For Functions/Methods

Describe what the function does, not how it does it:

```go
// FullName returns the full display name of the user.
func (u *User) FullName() string {
    return u.firstName + " " + u.lastName
}
```

Show an example if it makes sense.
Describe side effects, if any.
Notice if the function may panic and try to explain why.

```go
// Tokenize splits the input string into a slice of substrings
// based on the specified delimiter and returns a slice of substrings
// and an error if the operation fails.
//
// Panics if the delimiter is an empty string.
func Tokenize(input string, delimiter string) ([]string, error) {
  // ...
}
```

### No Comments in Function Bodies

Do not write comments inside function bodies.
If something matters, put it in the doc comment of the function.


## Output Format

- Check if doc.go exists in the package root
- If doc.go doesn't exist, create it with the package comment
- Process each file in the package
- Document all symbols following the rules above
- Ensure all documentation follows GoDoc conventions
- Maintain consistency with the existing codebase style
- Document BOTH exported and unexported types and functions
- Document type aliases and describe what the alias used for
- Write in the specified language, or English if none was given
- Run `go build ./...` on the documented package to verify the changes compile;
  if build fails, fix the introduced error before finishing

## Edge cases

- If package comment defined in other file — skip doc.go creation
- Skip existing inline comments; only add the missing doc comments. With auto-mode on, additionally review
and fix existing doc comments for misspellings and clarity
- If there are more than four parameters (excluding context.Context) or three returns values,
try to describe each parameter and return value clearly and concisely
- Document embedded fields only for types declared
in the same package or package-local aliases.
Do not re-document imported embedded types
- Don't document *_test.go files
- Don't touch //go:generate, //go:build constraints

## Example

```go
// User describes an account in the customer area of an online store.
//
// User stores account data and exposes it through public methods.
// All fields are unexported to keep the state encapsulated.
type User struct {
    // id stores the stable internal identifier of the user.
    //
    // The value is used to reference the user in storage, logs,
    // and communication between application components.
    id string

    // email stores the email address of the user.
    //
    // The value is used for authentication, notifications,
    // and order-related communication.
    email string

    // firstName stores the personal name of the user.
    //
    // The value is used in the profile and other interface elements
    // that address the user directly.
    firstName string

    // lastName stores the family name of the user.
    //
    // The value is used together with firstName when the application
    // needs to show the full name of the user.
    lastName string
}

// NewUser creates a new User instance
// with the provided account data.
func NewUser(
    id string,
    email string,
    firstName string,
    lastName string,
) *User {
    return &User{
        id: id,
        email: email,
        firstName: firstName,
        lastName: lastName,
    }
}

// ID returns the stable internal identifier of the user.
func (u *User) ID() string {
    return u.id
}

// Email returns the email address of the user.
func (u *User) Email() string {
    return u.email
}

// FullName returns the full display name of the user.
func (u *User) FullName() string {
    return u.firstName + " " + u.lastName
}
```
