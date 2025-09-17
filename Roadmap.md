Welcome to the Chrysalis Roadmap!

I'm using the method described in this [suite of posts](https://norasandler.com/2017/11/29/Write-a-Compiler.html) that is based on Abdulaziz Ghuloum’s ["An Incremental Approach to Compiler Construction"](http://scheme2006.cs.uchicago.edu/11-ghuloum.pdf) as a roadmap.
So the project will be divided into stages and each stage will implement new language features.

## Stage 1
At the end of this stage, the compiler should be able to compile a simple program with a main function that returns an integer. (See example below)
```
int main()
{
    return 2;
}
```
This stage is made of several steps:
- [x] Chrysalis can tokenize (or lex) all stage 1 examples in the test suite.
- [x] Chrysalis can parse a list of tokens to return an AST (abstract syntax tree).
- [x] Using the AST, Chrysalis can generate x86_64 assembly code.

## Stage 2
At the end of this stage, the compiler should be able to compile a simple program with a main function that returns an integer from a variable on the stack. (See example below)
```
int main()
{
    int retval = 0;

    return retval;
}
```
Language support addition:
- Creating `int` variables.
- Assigning integer literal to `int` variables.
- Using `int` variable in `return` statements.

Requirements for stage2 validation:
- [x] Chrysalis can tokenize (or lex) all stage 2 examples in the test suite.
- [x] Chrysalis can parse a list of tokens to return an AST.
- [x] The parser is made more general.
- [x] Using the AST, Chrysalis can generate x86_64 assembly code for stage 2 test files.
- [x] No regression - all previous stages tests still pass.

## Stage 3
At the end of this stage, the compiler should be able to compile a simple program that can add values. These values can either be an integer literal or a variable. (See example below)
```
int main()
{
    int retval = 4 + 2;

    return retval;
}
```
Language support addition:
- Addition expression with '+' sign.
- Chained addition expression (2 + 3 + var + 5...).
- Assigning addition expression to variable.
- Using addition expression in 'return' statement.

Requirements for stage3 validation:
- [x] Chrysalis can tokenize (or lex) all stage 3 examples in the test suite.
- [x] Chrysalis can parse a list of tokens to return an AST.
- [x] Using the AST, Chrysalis can generate x86_64 assembly code for stage 3 test files.
- [x] No regression - all previous stages tests still pass.

## Stage 4
At the end of this stage, the compiler should be able to compile a simple program that has multiple functions and can call them. (See example below)
```
int add(int a, int b)
{
    return a + b;
}

int main()
{
    int retval = add(5, 2);

    return retval;
}
```
Language support addition:
- Multiple functions within a file.
- Functions with int parameters.
- Calling functions.
- Assigning function return value to a variable.
- Using a function call in 'return' statement.

Requirements for stage4 validation:
- [ ] Chrysalis can tokenize (or lex) all stage 4 examples in the test suite.
- [ ] Chrysalis can parse a list of tokens to return an AST.
- [ ] Using the AST, Chrysalis can generate x86_64 assembly code for stage 4 test files.
- [ ] No regression - all previous stages tests still pass.

## Future work
At the end of a stage, I decide what I want to do next.
The features coming after Stage 4 are yet to be decided.