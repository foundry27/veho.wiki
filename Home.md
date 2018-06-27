# User Guide
The veho project aims to significantly streamline the development of Controller Area Network (CAN) applications by handling the optimization of requirements for CAN nodes and production of software representations of specified CAN busses automatically.

Going through source code isn't always the best way to get acquainted with a project, so this wiki exists to try to provide comprehensible explanations behind how the veho library functions, and to introduce readers to some of the design decisions that went on in the library's development process.

*This wiki is a work in progress! Significant parts thereof are still under construction.*

* Design Details: how the core components of the library work
    * [Facets:](https://github.com/foundry27/veho/wiki/Facets) how controller-specific functionality is enabled throughout the library
    * [Optimization Engine:](https://github.com/foundry27/veho/wiki/Optimization-Engine) how node specifications are optimized for their target platform