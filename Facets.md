# Overview
The bus construction and instantiation processes are primarily handled through **facets**. A facet is an individual unit of functionality for a veho component as defined for a particular **controller capability** (which are the abstract representations of a unit of functionality), and are used as a way to discretely compartmentalize what the construction and instantiation processes are doing.

Facets are split into two types: *builder* facets and *template* facets, corresponding to units of functionality for bus construction and instantiation respectively. Builder facets are defined by partially specializing the `builder_facet` structure with the capability type the facet is implementing, as shown here:
```c++
template <typename Config>
struct builder_facet<Config, my_capability> {
    //implementation
};
```
And template facets are defined in a similar way, as shown here:
```c++
template <typename CompiletimeConfig, typename RuntimeConfig>
struct template_facet<CompiletimeConfig, RuntimeConfig, my_capability> {
    //implementation
};
```

Any `builder_facet` instantiation in veho can be assumed to inherit from the `bus_template_builder` class and is marked as a friend to it, allowing any specialization thereof to access the internals of the bus builder instance from which it inherits. This allows builder facets to access the values stored internally in a bus builder's `config` field, and act as an extension to the builder. The `builder_facet` class differs from the `builder_extension` class in that it implements functionality for a particular abstract controller capability instead of for a particular controller variety.

In the same fashion, `template_facet` can be assumed to inherit from the `bus_template` class and is marked as a friend to it too, giving it similar access to the `compiletime_config` and `runtime_config` fields of said class.

Any `builder_facet` or `template_facet` specialization that is defined and has a matching controller capability flag present in the capability list for a given target controller will be automatically inherited by the `bus_template_builder` and `bus_template` classes respectively.

# Capability Data
Facets store their state in the form of **capability data** structures, which are handled through compiletime and runtime config instances as outlined in (the config design page). Stateful facets each have their own unique capability data structures, for both compiletime and runtime configs.