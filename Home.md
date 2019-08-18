Welcome to the dynamic-cast-with-SystemVerilog wiki!

I noticed that different simulators (or even different versions of the same simulator) show different behavior about dynamic cast when source expression evaluates to null. Here is what LRM (IEEE 1800-2012) states:
>  8.16 Casting

    ... When $cast is applied to class handles, it succeeds in only three cases:

    1) The source expression and the destination type are assignment compatible,
       that is, the destination is the same type or a superclass of the source expression.

    2) The type of the source expression is cast compatible with the destination type,
       that is, either:

        the type of the source expression is a superclass of the destination type, or
        the type of the source expression is an interface class (see 8.26)

    and the source is an object that is assignment compatible with the destination type.
    This type of assignment requires a run-time check as provided by $cast.

    3) The source expression is the literal constant null.

    In all other situations $cast shall fail, particularly when the source and destination
    types are not cast compatible, even if the source expression evaluates to null. ...

Here is the link to the same test case in EDA playground:

[Dynamic cast when source expression is null](https://www.edaplayground.com/x/6NeB)

And here is the same question asked (... and never answered - sigh!) on [Stack Overflow](https://stackoverflow.com/questions/49832620/dynamic-cast-when-source-expression-evaluates-to-null)

I wonder which simulator is correctly interpreting the LRM when the source expression evaluates to null in every possible "flavor".

