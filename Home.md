# Description of NDN-Lite Schematized Trust Implementation

## Introduction

This repository contains a test implementation for schematized trust (which is described in this paper https://named-data.net/wp-content/uploads/2015/11/schematizing_trust_ndn.pdf) for the NDN-Lite library. It is suggested to read this paper before reading this description of the NDN-Lite implementation of schematized trust.

This implementation uses the tiny-regex-c library (which can be found here https://github.com/kokke/tiny-regex-c) for basic regex search functionality (i.e., checking for wildcard specializer matches); the higher level schematized trust parsing functionalities (like checking for wildcard name component sequences, wildcard specializers, etc) are implemented on top of this.

The goal of this implementation is to be simple, small, and functional. As such, some features are not planned to be fully implemented; these limitations are listed below:
* It is currently planned to only allow for an arbitrarily constant amount of sub-pattern group captures (i.e., the limit may be five, and so an NDN Trust Schema pattern like (<>)(<>)(<>)(<>)(<>)(<>)<test> would be rejected by the implementation)

In the next sections, the logic and algorithms used by the implementation will be described, grouped by the functionality they achieve. 
* First, the solution for baseline regex matching will be described (i..e, how to match a pattern <>*<test> with the name <hi><there><test>). 
* Second, the solution for sub-pattern group capture will be described (i.e., given a pattern (<>*)<test> and a name /this/is/a/test, how to recover the value of the (<>*) sub-pattern group capture, which in this case would be /this/is/a). 
* Third, the solution for sub-pattern group capture referencing will be described (i.e., given a rule with data name pattern (<>*)<apple> and a key name pattern \0<banana>, how to correctly accept (data name, key name) pairs of the form (/*arbitrary-prefix*/apple, /*arbitrary-prefix*/banana), where both *arbitrary-prefix*'s are the exact same name.
* Fourth, the solution for rule referencing will be described (i.e., given a rule with data name pattern <test>*(<>*)<test> and key name pattern rule_reference(\0), how to invoke the rule_reference rule to check the key's name against its key locator name while also passing in the value of (<>*) for the 0th sub-pattern match in the rule_reference rule's data name)

## Brief Review of Concepts in Schematized Trust

To help the reader, below is given a summary of concepts from the schematized trust paper, as well as how they are mapped into the implementation.

<a href="url"><img src="https://github.com/peurpdapeurp/ndn-lite-trust-schema-testing/blob/master/wiki_pics/schematized_trust_table_1.png" align="center" height="380.43" width="600" ></a>
