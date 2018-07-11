# Design
## Core Pass
```
kind: type/value multifunction
in_types:
    type Controller;
    map<type, type> MatcherToCallbackMap;
    tuple<type...> CallbackTuple;
in_values:
    CallbackTuple callbacks;
out_types:
    map<type, type> UpdatedMatcherToCallbackMap;
    tuple<type...> UpdatedCallbackTuple;
out_values:
    UpdatedCallbackTuple updated_callbacks;
undefined_types:
    is_range<Matcher>;
    is_exact<Matcher>;
    filter<Container, Predicate>;
    key_filter<Predicate><Entry>;
    transform<Container, Function>;
    value_transform<Function><Entry>;
    to_base_callback_if_optimized<Callback>;
    push_back<Sequence, Type>;
    map_insert<Map, Key, Value>;
undefined_values:
    push_back(sequence, value);
    to_base_callback_if_optimized(callback);
logic:
    type MatcherToBaseCallbackMap = transform<MatcherToCallbackMap, value_transform<to_base_callback_if_optimized>>;
    type ExactMatcherToBaseCallbackMap = filter<MatcherToBaseCallbackMap, key_filter<is_exact>>;
    type BaseCallbacks = transform<Callbacks, to_base_callback_if_optimized>;

    auto base_callbacks = transform(callbacks, to_base_callback_if_optimized);

    for <type [Matcher, Callback] : MatcherToBaseCallbackMap> {
        if <is_range<Matcher>> {
            type ExactMatchedEntriesWithinRange = filter<ExactMatcherToCallbackMap, key_filter<is_id_within_range<Matcher>>>;
            type ExactMatchedCallbacksWithIDs = zip_exact_matcher_ids_with_callbacks<ExactMatchedEntriesWithinRange>;
            type UnifiedCallback = exacts_within_range_callback_unifier<Controller, Matcher, ExactMatchedCallbacksWithIDs>;
            map_insert<UpdatedMatcherToCallbackMap, Matcher, UnifiedCallback>;
            push_back<UpdatedCallbackTuple, UnifiedCallback>;

            auto base_callbacks_with_ids = ExactMatchedCallbacksWithIDs(base_callbacks);
            push_back(updated_callbacks, UnifiedCallback(get<Callback>(callbacks), base_callbacks_with_ids));
        } else {
            map_insert<UpdatedMatcherToCallbackMap, Matcher, Callback>;
            push_back<UpdatedCallbackTuple, Callback>;

            push_back(updated_callbacks, get<Callback>(callbacks));
        }
    }
```

## is_id_within_range
```
kind: type lambda
in_types:
    type RangeMatcher;
out_values:
    boolean;
logic<type ExactMatcher>:
    return (ExactMatcher::id >= RangeMatcher::lower_bound && ExactMatcher::id <= RangeMatcher::upper_bound);
```

## zip_exact_matcher_ids_with_callbacks
```
kind: type/value function
in_types:
    map<type, type> ExactMatcherToCallbackMap;
    tuple<type...> CallbackTuple;
out_types:
    tuple<type...> ZippedIDAndCallbackList;
out_values:
    ZippedIDAndCallbackList callbacks_with_ids;
undefined_types:
    push_back<Sequence, Type>;
    id_and_callback<ID, Callback>;
undefined_values:
    push_back(sequence, value);
logic:
    for <type [ExactMatcher, Callback] : ExactMatcherToCallbackMap> {
        type zipped = id_and_callback<ExactMatcher, Callback>;
        push_back<ZippedIDAndCallbackList, zipped>;

        push_back(callbacks_with_ids, zipped(get<Callback>(CallbackTuple)));
    }
```

## exacts_within_range_callback_unifier
```
kind: value lambda
in_types:
    type Controller;
    type RangeCallback;
    typename ZippedIDAndCallbackTuple;
in_values:
    RangeCallback range_callback;
    ZippedIDAndCallbackTuple callbacks_with_ids;
logic(frame<Controller> frame):
    range_callback(frame);
    for (auto callback_with_id : callbacks_with_ids) {
        if (callback_with_id::id == frame.id) {
            callback_with_id(frame);
        }
    }
```