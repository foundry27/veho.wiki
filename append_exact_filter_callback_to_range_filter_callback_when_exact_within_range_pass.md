# Design
## Core Pass
```
in_types:
    type Controller;
    map<type, list<type...>> MatcherToCallbackMap;
    tuple<type...> CallbackTuple;
in_values:
    CallbackTuple callbacks;
out_types:
    map<type, type> UpdatedMatcherToCallbackMap;
    tuple<type...> UpdatedCallbackTuple;
out_values:
    UpdatedCallbackTuple updated_callbacks;
external:
    map_insert<Map, Key, Value>;
    push_back<List, Type>;
    push_back(list, value);
logic:
```