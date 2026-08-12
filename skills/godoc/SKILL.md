---
name: godoc
description: Documents all code in a Go package
---

## Task

Document ALL code in the specified Go package following GoDoc conventions
and the project's style guide from STYLE.md.

## Input

1. [Required] Path to directory where the package is placed
2. [Optional] The name of method, function, field, struct or something else that is to be documented
3. [Optional] The language in which the documentation should be described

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

## Documentation Style

Follow the GoDoc conventions from STYLE.MD:

### General Rules

- Every symbol must have a clear and concise comment
- Use full sentences with proper punctuation
- No inline comments inside function bodies

### Sentence Structure

- First sentence should be a short summary starting with the symbol name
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

If it possible, describe the field with one sentence.

#### For Functions/Methods

Describe what the function does, not how it does it:

```go
// FullName returns the full display name of the user.
func (u *User) FullName() string {
    return u.firstName + " " + u.lastName
}
```

Try to describe each parameter and return value clearly and concisely.
Show an example if it makes sense.
Notice if the function may panics and try to explain why.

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

1. Check if doc.go exists in the package root
2. If doc.go doesn't exist, create it with the package comment
3. Process each file in the package
4. Document all symbols following the rules above
5. Ensure all documentation follows GoDoc conventions
6. Maintain consistency with the existing codebase style
7. Document BOTH exported and unexported types and functions

## Package Example

```go
package user

// User describes an account in the customer area of an online store.
type User struct {
    // id stores the stable internal identifier of the user.
    id string

    // email stores the email address of the user.
    email string

    // firstName stores the personal name of the user.
    firstName string

    // lastName stores the family name of the user.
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
