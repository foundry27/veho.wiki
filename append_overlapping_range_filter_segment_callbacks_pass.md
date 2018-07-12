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
    filter<Container, Predicate>;
    key_filter<Predicate><Entry>;
    push_back<Sequence, Type>;
    map_insert<Map, Key, Value>;
undefined_values:
    push_back(sequence, value);
logic:
    type RangeMatcherToCallbackMap = filter<MatcherToCallbackMap, key_filter<is_range>>;
    for <type [RangeMatcher, Callback] : RangeMatcherToCallbackMap> {
        type WorkingMap = map_remove<RangeMatcherToCallbackMap, RangeMatcher>;
        type OverlappingRangeMatcherToCallbackMap = filter<WorkingMap, does_range_overlap_with_other>;
        type RangeMatchedCallbacksWithBounds = zip_range_matcher_bounds_with_callbacks<OverlappingRangeMatcherToCallbackMap, CallbackTuple>;
        type UnifiedCallback = overlapping_ranges_callback_unifier<Controller, Callback, RangeMatchedCallbacksWithBounds>;
        map_insert<UpdatedMatcherToCallbackMap, Matcher, UnifiedCallback>;
        push_back<UpdatedCallbackTuple, UnifiedCallback>;

        auto callbacks_with_bounds = RangeMatchedCallbacksWithBounds(callbacks);
        push_back(updated_callbacks, UnifiedCallback(get<Callback>(callbacks), callbacks_with_bounds));
    }
```

## zip_range_matcher_bounds_with_callbacks
```
kind: type/value function
in_types:
    map<type, type> RangeMatcherToCallbackMap;
    tuple<type...> CallbackTuple;
out_types:
    tuple<type...> ZippedBoundsAndCallbackList;
out_values:
    ZippedBoundsAndCallbackList callbacks_with_bounds;
undefined_types:
    push_back<Sequence, Type>;
    bounds_and_callback<LowerBound, UpperBound, Callback>;
undefined_values:
    push_back(sequence, value);
logic:
    for <type [RangeMatcher, Callback] : RangeMatcherToCallbackMap> {
        type zipped = bounds_and_callback<RangeMatcher::lower, RangeMatcher::upper, Callback>;
        push_back<ZippedBoundsAndCallbackList, zipped>;

        push_back(callbacks_with_bounds, zipped(get<Callback>(CallbackTuple)));
    }
```
## does_range_overlap_with_other
```
kind: type lambda
in_types:
    type ComparingRangeMatcher;
out_values:
    boolean;
logic<type RangeMatcher>:
    return (RangeMatcher::upper >= ComparingRangeMatcher::lower && RangeMatcher::lower <= ComparingRangeMatcher::upper);
```

## overlapping_ranges_callback_unifier
```
kind: value lambda
in_types:
    type Controller;
    type OriginalCallback;
    tuple<type...> CallbackAndRangeTuple;
in_values:
    OriginalCallback original_callback;
    CallbackAndRangeTuple callbacks_and_ranges;
logic(frame<Controller> frame):
    original_callback(frame);
    for (auto callback_zipped_with_range : callbacks_and_ranges) {
        if (frame.id >= callback_zipped_with_range.lower && frame.id <= callback_zipped_with_range.upper) {
            callback_zipped_with_range(frame);
        }
    }
```