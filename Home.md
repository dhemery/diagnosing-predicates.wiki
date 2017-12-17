A `SelfDescribingPredicate` is a predicate that can describe itself.

If you pass a `SelfDescribingPredicate` to `assertThat()`, any failure message describe the expectation obtained from the predicate, and also a string representation of the subject.

    assertThat(T subject, SelfDescribingPredicate<? super T> predicate)

A `DiagnosingPredicate` is a `SelfDescribingPredicate` that can diagnose a mismatching input. It functions similarly to a `Matcher`.

If you pass a `DiagnosingPredicate` to `assertThat()`, the failure message will use the expectation and the diagnosis provided by the predicate.

Because bare `Predicate`s may or may not describe themselves well, `assertThat()` does not trust them to diagnose failures.

In order to assert using bare `Predicate`s, you must supply a way for the assertion to generate an error message.

The first way is to supply a context:

    assertThat(String context, T subject, Predicate<? super T> predicate);

The failure message will include the context and a string representation of the subject.

The second way is to supply a *diagnoser,* a function that can describe why the subject failed:

    assertThat(T subject, Predicate<? super T> predicate, Function<T, String> diagnoser);

The failure message uses the diagnoser's diagnosis of the subject as its error message.

You may wish to override the default behavior of assertions that use `SelfDescribingPredicate` and `DiagnosingPredicate`.

If you pass a `Function<T,String>` as a diagnoser, the call goes to the bare `Predicate` version of `assertThat()`, which uses only the diagnoser to generate the error message.

There is one final version:

    assertThat(T subject, SelfDescribingPredicate<? super T> predicate, BiFunction<String, ? super T, String> diagnoser);

This allows you to build an error message that includes a `SelfDescribingPredicate`'s description in a non-standard way.