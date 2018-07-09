# Design
## Core Pass

/*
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
undefined:
    is_range<Matcher>;
    push_back<List, Type>;
    map_insert<Map, Key, Value>;
    push_back(list, value);
depends:
    make_range_matcher_to_callback_list_map<MatcherToCallbackMap>;
    replace_same_key_entries_in_map_with_entries_in_other<ExistingMap, MapWithReplacementEntries>;
    make_unified_callback_from_callback_list<Controller, CallbackList>;
logic:
    type RangeMatcherToCallbackListMap = make_range_matcher_to_callback_list_map<
        MatcherToCallbackMap
    >::RangeMatcherToCallbackListMap;
    
    type MatcherToCallbackListOrCallbackMap = replace_same_key_entries_in_map_with_entries_in_other<
        MatcherToCallbackMap, RangeMatcherToCallbackListMap
    >::UpdatedMap;

    for <type [Matcher, CallbackOrCallbackList] : MatcherToCallbackListOrCallbackMap> {
        if <is_range<Matcher>> {
            type UnifiedCallbackGetter = make_unified_callback_from_callback_list<Controller, CallbackOrCallbackList>;
            type UnifiedCallback = UnifiedCallbackGetter::UnifiedCallback;
            push_back<UpdatedCallbackTuple, UnifiedCallback>;
            map_insert<UpdatedMatcherToCallbackMap, Matcher, UnifiedCallback>;

            auto unified_callback = UnifiedCallbackGetter(callbacks).unified_callback;
            push_back(updated_callbacks, unified_callback);
        } else {
            push_back<UpdatedCallbackTuple, CallbackOrCallbackList>;
            map_insert<UpdatedMatcherToCallbackMap, Matcher, CallbackOrCallbackList>;

            push_back(updated_callbacks, get<CallbackOrCallbackList>(callbacks));
        }
    }
*/

//make_range_matcher_to_callback_list_map
/*
in_types:
    map<type, type> MatcherToCallbackMap;
out_types:
    map<type, list<type...>> RangeMatcherToCallbackListMap;
undefined:
    transform<Container, Function>;
    filter<Container, Predicate>;
    push_back<List, Type>;
    map_replace<Map, Key, UpdatedValue>;
    is_key_range<MapEntry>;
    wrap_value_in_list<MapEntry>;
logic:
    type RangeMatcherToCallbackListMap = transform<filter<MatcherToCallbackMap, is_key_range>, wrap_value_in_list>;
    type ExactMatcherToCallbackMap = filter<MatcherToCallbackMap, is_key_exact>;

    for <type [ExactMatcher, ExactCallback] : ExactMatcherToCallbackMap> {
        for <type [RangeMatcher, RangeCallbackList] : RangeMatcherToCallbackListMap> {
            if <ExactMatcher::id >= RangeMatcher::lower_bound && ExactMatcher::id <= RangeMatcher::upper_bound> {}
                type UpdatedRangeCallbackList = push_back<RangeCallbackList, ExactCallback>;
                map_replace<RangeMatcherToCallbackListMap, RangeMatcher, UpdatedRangeCallbackList>;
            }
        }
    }
*/

//replace_same_key_entries_in_map_with_entries_in_other
/*
in_types:
    map<type type> ExistingMap;
    map<type, type> MapWithReplacementEntries;
out_types:
    map<type, type> UpdatedMap;
undefined:
    map_contains_key<Map, Key>;
    map_insert<Map, Key, Value>;
    map_get<Map, Key>;
logic:
    for <type [Key, Value] : ExistingMap> {
        if <map_contains_key<MapWithReplacementEntries, Key>> {
            map_insert<UpdatedMap, Key, map_get<MapWithReplacementEntries, Key>>;
        } else {
            map_insert<UpdatedMap, Key, Value>;
        }
    }
*/

//make_unified_callback_from_callback_list
/*
in_types:
    type Controller;
    map<type, type> MatcherToCallbackMap;
    tuple<type...> CallbackTuple;
in_values:
    CallbackTuple callbacks;
out_types:
    type UnifiedCallback;
out_values:
    UnifiedCallback unified_callback;
undefined:
    get_base_callback(callback);
logic:
    auto callbacks = tuple<>();
    for <type Callback : CallbackList> {
        auto base_callback = get_base_callback(get<Callback>(callbacks));
        push_back(callbacks, base_callback);
    }
    unified_callback = exacts_within_range_callback_unifier();
*/

//exacts_within_range_callback_unifier
/*
in_types:
    type Controller;
    map<type, type> MatcherToCallbackMap;
    tuple<type...> CallbackTuple;
in_values:
    CallbackTuple callbacks;
logic(frame<Controller> frame):
    for <type [Matcher, Callback] : key_set<MatcherToCallbackMap>> {
        if <is_exact<Matcher>> {
            if (frame.id == Matcher::id) {
                get<Callback>(callbacks)(frame);
            }
        } else if <is_range<Matcher>> {
            get<Callback>(callbacks)(frame);
        } else <compilation_error>
    }
*/