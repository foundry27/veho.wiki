# Introduction
The Veho project aims to significantly streamline the development of Controller Area Network (CAN) applications by taking a set of requirements from a developer, and automatically handling the generation of an optimized implementation of those requirements for the target platform, saving development time over manually writing code to fulfill the sets of requirements for each CAN node a project might necessitate, with the potential for logic bugs and unintended performance bottlenecks to exist in each. This document aims to outline the core specification for the Veho project, including user requirements for which pieces of functionality should be publicly exposed and how they should be able to be used, and technical requirements for the constraints on how each exposed piece of functionality should function.

A background in [the functioning of CAN systems](http://www.ti.com/lit/an/sloa101b/sloa101b.pdf) is recommended before reading this document. Higher-level overviews of the individual facets of the project can be found in the other sections of the project wiki.

# General Description
Given a set of expectations for the periodic and spontaneous inputs and outputs to a CAN node, a set of technical capacities and limitations for the hardware platform which will be supporting the node, and a set of optional constraints detailing how each input and output should be processed and what information a user needs to retain about each, Veho will be able to generate freestanding code which, when run on the target platform, will handle the processing of each expected input and facilitate the dispatch of each expected output. Traditionally, an embedded software developer would have been expected to either hand-write the (typically verbose and difficult-to-understand) code to configure a target platform to their specifications or rely on a vendor-supplied low-level abstraction layer to do the same, after doing preliminary design and analysis work to determine how best to use the available hardware resources to accomplish their goals. Semiconductor and software design company ARM Holdings estimated in 2016 that there was [an average of 40-50 discrete processors](https://community.arm.com/cfs-file/__key/telligent-evolution-components-attachments/01-2142-00-00-00-00-72-27/The-Functional-Safety-Imperative-in-Automotive-Design.pdf) in the average car, with higher-end cars commonly containing over 120 discrete processors; if the aforementioned design system was applied to each, the tedious and inherently complex nature of the processes involved may lead to an increase in overall development time and cost, along with a higher chance that logic bugs exist in the produced code. By automatically generating the necessary configuration code for the target platform and automatically allocating hardware resources to most effectively carry out each required task, those time-consuming and complex steps are avoided, allowing the development of the core logic behind each CAN node to be prioritized.

Given the typically resource-constrained nature of embedded platforms, it is generally best to design software for those platforms to only make use of what's strictly necessary for the requirements of that software to be fulfilled. One of the core design goals of Veho, then, is to be zero-overhead, allowing CPU time to be allocated to user code as much as possible. Another goal is to make the user requirement optimization areas of the project able to be formally verified, so as to ensure that safety and consistency guarantees for projects using Veho are met.

# Requirements
### As a user configuring a node, I...
* can listen for and receive a frame with a specific ID from the surrounding network
* can listen for and receive any frame which has an ID within a specific range of IDs from the surrounding network
* can retain a buffer of the last N frames received through a specific _frame matcher_
* can respond in real-time to a frame if the target platform supports such events
* can intermittently transmit a frame to the surrounding network
* can support spontaneously transmitting a frame to the surrounding network
* can respond to a remote frame with a specific ID requesting the transmission of a data frame

### As the system optimizing the reception of frames, I...
* can take any two _frame callbacks_ with the same _frame matcher_ and combine them into a single callback executing both actions
* can take two _frame callbacks_ with exact ID _frame matchers_ and combine them into a single callback with a range _frame matcher_ encapsulating the two, and internal logic to call the appropriate exact _frame matcher_ callback if a frame with the ID of the upper or lower bound of the range is received

# Glossary
* Frame Matcher: a requirement that a CAN frame must meet for it to be processed by a specific callback. This might be an exact match for its ID, whether its ID falls within a specific ID range, or another requirement.
* Frame Callback: a block of code which is executed when a frame matching a specific _frame matcher_ is encountered