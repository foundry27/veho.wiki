# Overview
One of the key components of veho is the CAN node specification optimization engine, a system for taking a set of CAN frame listeners and transforming them into a functionally equivalent set of listeners that is either _a)_ reduced to meet the constraints of the target CAN controller, or _b)_ expanded to make maximal use of the target CAN controller's resources. The engine is split up into several possible stages of optimization, namely preprocessing, normalization, reduction, and expansion.

Each optimization stage is composed of _passes_, which can be defined as classes with the following structure:
```c++
template <typename Controller, typename TypeMap, typename Callbacks>
struct optimization_pass {
    constexpr optimization_pass(Callbacks&& callbacks);

    using pass_category = /*pass tag*/

    using updated_type_map_type = /*type map after optimization pass is ran*/

    using updated_callbacks_type = /*callback set after optimization pass is ran*/

    updated_callbacks_type new_callbacks;
};
```
An optimization pass must be constructible in a constexpr context, since the listener optimization process takes place entirely at compiletime. In any given optimization pass, the type `pass_category` must be defined as one of the following tags, in the `veho::facet::receiver::optimization` namespace:
- `preprocessing_pass_tag`
- `normalization_pass_tag`
- `reduction_pass_tag`
- `expansion_pass_tag`

The pass tag used must correspond with the optimization stage the pass is designed to be ran in; for example, a pass in the normalization stage must have a member typedef equivalent to `using pass_category = normalization_pass_tag`. Lastly, each optimization pass must also produce three results: the type representation of the updated type map, the type representation of the updated callbacks, and the value representation of the updated callbacks.

# Preprocessing
The _preprocessing_ stage is designed to ensure that the collection of frame listeners passed through the optimization process is a unique set, which is a necessary precondition for the other optimization stages.

## unify_identically_filtered_callbacks_pass

```
in_types:
    map<type, list<type...>> MatcherToCallbackListMap;
    tuple<type...> CallbackTuple;
in_values:
    CallbackTuple callbacks;
out_types:
    map<type, type> MatcherToUnifiedCallbackMap;
    tuple<type...> UpdatedCallbackTuple;
out_values:
    UpdatedCallbackTuple updated_callbacks;
given:
    map_insert<Map, Key, Value>;
    push_back<List, Type>;
    push_back(list, value);
logic:
    for <type [Matcher, CallbackTypeList] : MatcherToCallbackListMap> {
        type CallbacksToUnifyGetter = get_callbacks_to_unify<CallbackTypeList, CallbackTuple>;
        type UnifiedCallbackType = callback_unifier<CallbacksToUnifyGetter::CallbacksToUnify>;

        map_insert<MatcherToUnifiedCallbackMap, Matcher, UnifiedCallbackType>;
        push_back<UpdatedCallbackTuple, UnifiedCallbackType>;

        auto callbacks_to_unify = CallbacksToUnifyGetter(callbacks).callbacks_to_unify;
        auto unified_callback = UnifiedCallbackType(callbacks_to_unify);

        push_back(updated_callbacks, unified_callback);
    }
```
```
identifier: get_callbacks_to_unify
in_types:
    list<type...> CallbackTypeList;
    tuple<type...> CallbackTuple;
in_values:
    CallbackTuple callbacks;
out_types:
    tuple<type...> CallbacksToUnify;
out_values:
    CallbacksToUnify callbacks_to_unify;
given:
    push_back<List, Type>;
    push_back(list, value);
logic:
    for <type CallbackType : CallbackTypeList> {
        push_back<CallbacksToUnify, CallbackType);
        push_back(callbacks_to_unify, get(callbacks, CallbackType));
    }
```
```
identifier: callback_unifier
in_types:
    tuple<type...> CallbacksToUnify;
in_values:
    CallbacksToUnify callbacks;
out_values:
    this;
logic(auto data):
    for (auto callback : callbacks) {
        callback(data);
    }
```

# Normalization
The normalization stage takes the set of listeners and ensures that all listeners with overlapping frame selection semantics (i.e. exact frame id matchers within frame id range matchers, frame id range matchers with overlapping ranges, etc.) have their callbacks unified together.

## append_exact_filter_callback_to_range_filter_callback_when_exact_within_range_pass

## append_overlapping_range_filter_segment_callbacks_pass

## append_range_filter_callback_to_exact_filter_callback_when_exact_within_range_pass

# Reduction

## condense_closest_exact_filters_to_range_pass

## condense_closest_range_filters_to_super_range_pass

## extend_range_filter_to_encapsulate_closest_exact_filter_pass

# Expansion