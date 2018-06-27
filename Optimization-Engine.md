# Overview
One of the key components of veho is the CAN node specification optimization engine, a system for taking a set of CAN frame listeners and transforming them into a functionally equivalent set of listeners that is either a) reduced to meet the constraints of the target CAN controller, or b) expanded to make maximal use of the target CAN controller's resources. The engine is split up into several possible stages of optimization, namely preprocessing, normalization, reduction, and expansion.

# Preprocessing
The preprocessing stage is designed to ensure that the collection of frame listeners passed through the optimization process is a unique set, which is a necessary precondition for the other optimization stages.

## unify_identically_filtered_callbacks_pass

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