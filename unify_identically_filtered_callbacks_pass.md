# Design
## Core Pass
```
kind: type/value multifunction
in_types:
    type Controller;
    map<type, list<type...>> MatcherToCallbackListMap;
    tuple<type...> CallbackTuple;
in_values:
    CallbackTuple callbacks;
out_types:
    map<type, type> MatcherToUnifiedCallbackMap;
    tuple<type...> UpdatedCallbackTuple;
out_values:
    UpdatedCallbackTuple updated_callbacks;
undefined_types:
    map_insert<Map, Key, Value>;
    push_back<Sequence, Type>;
undefined_values:
    push_back(sequence, value);
logic:
    for <type [Matcher, CallbackTypeList] : MatcherToCallbackListMap> {
        type CallbacksToUnify = get_callbacks_to_unify<CallbackTypeList, CallbackTuple>;
        type UnifiedCallbackType = callback_unifier<Controller, CallbacksToUnify>;
        map_insert<MatcherToUnifiedCallbackMap, Matcher, UnifiedCallbackType>;
        push_back<UpdatedCallbackTuple, UnifiedCallbackType>;

        auto callbacks_to_unify = CallbacksToUnify(callbacks);
        auto unified_callback = UnifiedCallbackType(callbacks_to_unify);
        push_back(updated_callbacks, unified_callback);
    }
```
## get_callbacks_to_unify
```
kind: type/value function
in_types:
    list<type...> CallbackTypeList;
    tuple<type...> CallbackTuple;
in_values:
    CallbackTuple callbacks;
out_types:
    tuple<type...> CallbacksToUnify;
out_values:
    CallbacksToUnify callbacks_to_unify;
undefined_types:
    push_back<Sequence, Type>;
undefined_values:
    push_back(sequence, value);
logic:
    for <type CallbackType : CallbackTypeList> {
        push_back<CallbacksToUnify, CallbackType);

        push_back(callbacks_to_unify, get(callbacks, CallbackType));
    }
```
## callback_unifier
```
type: value lambda
in_types:
    type Controller;
    tuple<type...> CallbacksToUnify;
in_values:
    CallbacksToUnify callbacks;
logic(frame<Controller> frame):
    for (auto callback : callbacks) {
        callback(frame);
    }
```