# Design
## Core Pass
```
type MatcherToCallbackMap;

type RangeMatcherToCallbackMap = filter<MatcherToCallbackMap, key_filter<is_range>>;
for <type [OuterMatcher, OuterCallback] : RangeMatcherToCallbackMap> {
    type OverlappingRangeMatcherToCallbackMap = filter_overlapping_entries<map_remove<RangeMatcherToCallbackMap, OuterMatcher>, OuterMatcher>;
    
}
```

## filter_overlapping_entries
```
type RangeMatcherToCallbackMap;
type OuterMatcher;

type OverlappingRangeMatcherToCallbackMap = map<>;
for <type [InnerMatcher, InnerMatcher] : RangeMatcherToCallbackMap> {
    if <InnerMatcher::upper >= OuterMatcher::lower && InnerMatcher::lower <= OuterMatcher::upper> {
        map_insert<OverlappingRangeMatcherToCallbackMap, InnerMatcher, InnerMatcher>;
    }
}
return OverlappingRangeMatcherToCallbackMap;
```