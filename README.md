# Java Email Builder

This project demonstrates the Builder Design Pattern in Java.

It creates two different representations of the same email using the same construction steps:

- `EmailObjectBuilder` → `Email` object
- `EmailTextBuilder` → text representation

## Structure

- `Email` — Product
- `EmailBuilder` — Builder interface
- `EmailObjectBuilder` — Concrete Builder
- `EmailTextBuilder` — Concrete Builder
- `EmailDirector` — Director
- `Main` — Client

The Director contains predefined email configurations and works only with the `EmailBuilder` interface.

## Run

Run the `Main` class in IntelliJ IDEA. The demo builds two representations of an email; it does not send either one.
