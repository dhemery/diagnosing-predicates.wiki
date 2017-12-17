A `SelfDescribingPredicate` is a predicate that can describe itself.

A `DiagnosingPredicate` is a `SelfDescribingPredicate` that can diagnose a mismatching input. It functions similarly to a `Matcher`.

## Assert Boolean Values

    assertThat(String errorMessage, boolean value);

If the assertion fails,
the assertion uses the given error message when it throws `AssertionError`.

## Assert Using Self-Describing Predicates

    assertThat(T subject, SelfDescribingPredicate<? super T> predicate);

If the assertion fails,
it obtains the predicate's description of itself
and the string representation of the subject,
and constructs an error message from those.

## Assert Using Diagnosing Predicates

    assertThat(T subject, DiagnosingPredicate<? super T> predicate);

If the assertion fails,
it obtains the predicate's description of itself
and the predicate's diagnosis of the subject,
and constructs the error message from those.

## Assert Using Bare Predicates

These methods allow using any predicate to test subjects.
Because callers might pass lambdas and method references as predicates,
and because lambdas and method references
describe themselves in ways
that are generally unhelpful in diagnosing assertion errors,
the following assertion methods require the caller to supply a means of describing mismatches.

You can supply a context for the assertion:

    assertThat(String context, T subject, Predicate<? super T> predicate);

If the assertion fails,
it constructs an error message
from the context
and the string representation of the subject.

You can supply a formatter that accepts the subject:

    assertThat(T subject, Predicate<? super T> predicate, Function<T, String> formatter);

If the assertion fails,
it applies the formatter to the subject,
and uses the result as the error message.

You can supply a formatter that accepts the predicate and the subject:

    <T, P extends Predicate<? super T>>
    assertThat(T subject, P predicate, BiFunction<? super P, ? super T, String> formatter);

If the assertion fails,
it applies the formatter to the predicate and the subject,
and uses the result as the error message.

