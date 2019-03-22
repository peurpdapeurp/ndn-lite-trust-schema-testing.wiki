# Description of NDN-Lite Schematized Trust Implementation

## Introduction

The implementation of schematized trust is based on this paper https://named-data.net/wp-content/uploads/2015/11/schematizing_trust_ndn.pdf. It is suggested to read this paper before reading the description of the NDN-Lite implementation of schematized trust.

This implementation uses the tiny-regex-c library (which can be found here https://github.com/kokke/tiny-regex-c) for basic regex search functionality (i.e., checking for wildcard specializer matches); the higher level schematized trust parsing functionalities (like checking for wildcard name component sequences, wildcard specializers, etc) are implemented on top of this.

The goal of this implementation is to be simple, small, and functional. As such, some features are not planned to be fully implemented; these limitations are described in section I.

The rest of the implementation description is split into the following sections:
* **I. Brief Overview of Schematized Trust Concepts in this Implementation**
  * contains brief review of concepts from the schematized trust paper, describes how they are implemented / represented in the library
* **II. Implementation of Baseline Trust Schema Component Matching (No sub-pattern captures)**
  * the solution for baseline regex matching is described (i..e, how to match the pattern <>\*\<test\> with the name /hi/there/test). 
* **III. Implementation of Sub-pattern Group Capture**
  * the solution for sub-pattern group capture is described (i.e., given a pattern (<>\*)\<test\> and a name /this/is/a/test, how to recover the value of the (<>\*) sub-pattern group capture, which in this case would be /this/is/a). 
* **IV. Implementation of Sub-pattern Group Capture Referencing**
  * the solution for sub-pattern group capture referencing will be described (i.e., given a rule with data name pattern (<>\*)\<apple\> and a key name pattern \0\<banana\>, how to correctly accept (data name, key name) pairs of the form (/*arbitrary-prefix*/apple, /*arbitrary-prefix*/banana), where both *arbitrary-prefix*'s are the exact same name.
* **V. Implementation of Rule Referencing**
  * the solution for rule referencing will be described (i.e., given a rule with data name pattern \<test\>(<>\*)\<test\> and key name pattern rule_reference(\0), how to invoke the rule_reference rule to check the key's name against its key locator name while also passing in the value of (<>\*) for the 0th sub-pattern match in the rule_reference rule's data name)

## I. Brief Overview of Schematized Trust Concepts in this Implementation

To help the reader, the following sections give a summary of concepts from the schematized trust paper, as well as how they are mapped into the implementation.

### a. How Trust Schemas are Represented

In the implementation, these elements of a schematized trust pattern definition are considered *ndn_trust_schema_pattern_component*'s. A grouping of these pattern components together creates an *ndn_trust_schema_pattern*. A grouping of two pattern's, one for a data name pattern and one for a key name pattern, creates an *ndn_trust_schema_rule*. A rule can be used to check a pair of *ndn_name_t*'s, interpreting one as a data name and one as a key name, to see if they are a match based on the rule's data name pattern and key name pattern.

### b. Brief Description of Different Trust Schema Pattern Components

<a href="url"><img src="https://github.com/peurpdapeurp/ndn-lite-trust-schema-testing/blob/master/wiki_pics/schematized_trust_table_1.png" align="center" height="277" width="434" ></a>

Above is given Table 1 from the schematized trust paper linked in the introduction, which shows the different types of trust schema pattern components. The implementation will support all of them, and a brief description of each, as well as any limitations in its functionality in the current implementation, are given below.

* <*name-value*> (NDN_TRUST_SCHEMA_SINGLE_NAME_COMPONENT)
  * this is a single name component, so it will match any single name component with the same value as it (i.e., <test> will match /test but not /orange)
  * this fully functions as expected
* <> (NDN_TRUST_SCHEMA_WILDCARD_NAME_COMPONENT)
  * this is a single wildcard component, so it will match with any single name component (but will not match zero name components, i.e. a pattern <><> would not match the name /test)
  * this fully functions as expected
* <>* (NDN_TRUST_SCHEMA_WILDCARD_NAME_COMPONENT_SEQUENCE)
  * this is a wildcard name component sequence, meaning zero or more name components are matched
  * this fully functions as expected
* (...)
  * this is a sub-pattern group capture
  * this functions as expected, although in order to simplify the implementation, there will be an arbitrary constant limit to how many sub-patterns captures are in a pattern
* \n (NDN_TRUST_SCHEMA_SUBPATTERN_INDEX)
  * this is a sub-pattern index reference
  * *this is still in development*
* [func] (NDN_TRUST_SCHEMA_WILDCARD_SPECIALIZER)
  * this is a wildcard specializer; func can be replaced with a regex expression, and this component will only match single name components whose values match that regex expression
  * functionality of this component is limited by the limitations of the tiny-regex-c library; regex expressions not supported by that library will give false negatives
* rule(arg1, arg2...) (NDN_TRUST_SCHEMA_RULE_REF)
  * this is a rule reference
  * *this is still in development*

## II. Implementation of Baseline Trust Schema Component Matching (No sub-pattern captures)

The baseline trust schema component matching is highly similar to the regex wildcard matching problem, which is described here: https://www.geeksforgeeks.org/wildcard-pattern-matching/

The solution currently implemented is based heavily on a solution contributed by a user on Leetcode for this problem, which is a greedy algorithm that allows for a simpler solution to sub-pattern matching and referencing.

The explanation for this solution can be found here: https://leetcode.com/problems/wildcard-matching/discuss/195150/Non-DP-O(N)-single-pass-solution-(requires-a-pass-through-the-pattern)

The code from which the library's implementation has been translated can be found here: https://leetcode.com/problems/wildcard-matching/discuss/129323/O(n)-simple-java

### III. Implementation of Sub-pattern Group Capture

The solution for sub-pattern group capture has been built on top of the solution for baseline regex matching. 

### a. Walk-through of Modified Baseline Regex Matching Solution To Allow For Sub-pattern Group Capture

**Need to insert figure for walk-through of modified baseline regex solution here**

### b. How this Algorithm has been Implemented

The indexing information described in the algorithm above is encoded in trust schema pattern components using a one-byte bit-field. The values of this bit-field for trust schema pattern components is populated upon initialization of a schema pattern, and the values that this bit-field encodes are shown in the figure below:

**Need to insert figure for sub-pattern match bit-field below**

### IV. Implementation of Sub-pattern Group Capture Referencing

The implementation of sub-pattern group capture referencing involves passing the sub-pattern match indexing information and a pointer to its associated data name to subsequent rule calls.

This is done through the function interface used for matching (data name, key name) pairs with a trust schema rule.

### V. Implementation of Rule Referencing

This is still being implemented; the general idea is to have a global storage of mappings from the names of rules to their associated ndn_trust_schema_rule_t object.

A rule is essentially just another name for an ndn_trust_schema_rule_t object.