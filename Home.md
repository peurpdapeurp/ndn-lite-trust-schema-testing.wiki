# Description of NDN-Lite Schematized Trust Implementation

## Introduction

This repository contains a test implementation for schematized trust (which is described in this paper https://named-data.net/wp-content/uploads/2015/11/schematizing_trust_ndn.pdf) for the NDN-Lite library. It is suggested to read this paper before reading this description of the NDN-Lite implementation of schematized trust.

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

It should also be noted that there is an extra implementation-specific component, the NDN_TRUST_SCHEMA_PADDING_COMPONENT, which is used to store sub-pattern match related information. A more detailed description of how this component assists in sub-pattern matching is given in a later section.

## II. Implementation of Baseline Trust Schema Component Matching (No sub-pattern captures)

### a. The Regex Wildcard Matching Problem

The solution to the implementation of baseline trust schema component matching is a well-known problem, the solution being the algorithmic technique *dynamic programming*.

Resources to learn about this problem, as well as the solution currently implemented inside of the library, are listed below (there will also be a walk-through of an example pattern to name match given later in this section):
* a text description of the problem and algorithm: https://www.geeksforgeeks.org/wildcard-pattern-matching/
* a practice problem to try to implement the solution yourself: https://leetcode.com/problems/wildcard-matching/
* a helpful video on the algorithm: https://www.youtube.com/watch?v=3ZDZ-N0EPV0

Essentially, the presence of wildcard sequence matching (in this case, the <>\* component) necessitates the checking of every possible name-to-pattern match in order to correctly get the value of a <>\* pattern component. 

As a brief illustrative example, imagine trying to match the pattern <>\*<test> against the name /whatever/test. Should this fail, since the <>\* captures both /whatever and /test, and then leaves no other name component for the \<test\> pattern component, or should this succeed since <>\* can just capture /whatever and let the \<test\> pattern component capture /test? 

Clearly it should succeed, but without enumerating all possible matches of pattern to name it is impossible to tell what the value that <>\* captures should be.

The main problem in checking every possible name-to-pattern match for a given pattern-name pair is that it is far too computationally expensive if done in the naive way; *dynamic programming* allows one to check all possible name-to-pattern matches with a reasonable time complexity, by using the solutions of smaller sub-matches to solve larger 
matches, and thereby reduce the work done by the algorithm.

### b. A Walk-through of the Current Regex Checking Implementation

**Need to insert figure for walk-through of baseline regex solution here**

### III. Implementation of Sub-pattern Group Capture

The solution for sub-pattern group capture has been built on top of the solution for baseline regex matching. 

The general idea is to backtrack the results table created by the *dynamic programming* solution for the baseline regex matching in order to populate a data structure containing indexing information for sub-matches. This allows for the recovery of what the actual value of a sub-pattern match was.

The key fact that allows for this solution is that the results table of the *dynamic programming* solution for baseline regex matching encodes the values of all sub-matches of larger matches, meaning the values of smaller sub-matches can be recovered if given the pattern, the name, and the associated results table.

A walk-through of the modified algorithm that allows for sub-pattern recognition is given below; the details of implementation will be described afterwards.

### a. Walk-through of Modified Baseline Regex Matching Solution To Allow For Sub-pattern Group Capture

**Need to insert figure for walk-through of modified baseline regex solution here**

### b. How this Algorithm has been Implemented

The indexing information described in the algorithm above is encoded in trust schema pattern components using a one-byte bit-field. The values of this bit-field for trust schema pattern components is populated upon initialization of a schema pattern, and the values that this bit-field encodes are shown in the figure below:

**Need to insert figure for sub-pattern match bit-field below**

In order to assist in the implementation of this algorithm, the *padding schema pattern component* was added. This allows for the storage of sub-pattern capture indexing information if a sub-pattern match is at the beginning or end of the pattern.

### IV. Implementation of Sub-pattern Group Capture Referencing

The implementation of sub-pattern group capture referencing involves passing the sub-pattern match indexing information and a pointer to its associated data name to subsequent rule calls.

This is done through the function interface used for matching (data name, key name) pairs with a trust schema rule.

### V. Implementation of Rule Referencing

This is still being implemented; the general idea is to have a global storage of mappings from the names of rules to their associated ndn_trust_schema_rule_t object.

A rule is essentially just another name for an ndn_trust_schema_rule_t object.