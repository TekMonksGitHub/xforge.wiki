# XForge - The Universal Build Tool

![](https://static1.squarespace.com/static/546d0411e4b03de55207a608/54d9f9b6e4b0af07ca2c59b9/5cb602ce104c7b3dc47cf6ff/1555432195606/Forge.jpg?format=2500w)

XForge is a build tool designed to be cross-platform and cross-language.

Unlike Gulp (JS Specific), Grunt (JS Specific), Ant (Java Specific), Maven (Java Specific) etc. XForge is designed to be language neutral.

Some salient features
* Build tasks which run in parallel, for the fastest build possible on multi-core processors.
* Ability to control the parallelization of the build pipeline, what should be serialized, what should not.
* Code versus Configuration - the opposite of make.
* Langauge Neutral - Support for all languages from Javascript, to Java, to Go to C/C++.
* Yes we said first-class support for C/C++, and other compiled languages like Go and Rust.
* Support for distributed and remote builds.
* Support for continuous builds.
* Supports extensions, for easy extensibility.
* Upcoming support for integrated cloud deployments.

XForge Build Scripts are pure Node.js code, parallel and asynchronous. 

This implies the build script itself can be run in a debugger as well, helping maintain complicated build scripts for large projects.

Basic installation instructions are on the [Getting Started](https://github.com/TekMonksGitHub/xforge/wiki/Getting-Started) page.