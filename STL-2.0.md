# STL 2.0

STL is a great library which demonstrated an entirely new approach to programming. For simple uses it tends to work very well but when things become any more complex it quickly becomes a lot hard to use STL. This article identifies problematic areas within STL and proposes approaches to solve them. It also describes how to overcome implementation problems with the proposed solutions.

# Introduction

STL is perceived to be different things depending on whom you ask. For this discussion STL is a system of concepts and a library of generic algorithms implemented in terms of these concepts. Normally, the term STL also refers to a library of iterator, function object, and container classes and class templates but these are not the focus of this discussion. This article primarily discusses problems resulting from the choice of concepts and how to improve the concepts to remove the problems. In this context the _use of STL_ refers to the application of algorithms from the STL library.
          
When using STL on simple sequences it generally works very well. On perceived short-coming noticed immediately is that applying an STL algorithm to an entire container is relatively clumpsy because it is necessary to obtain iterators to the begin and the end of the container. Thus, an often raised request is to get support for containers or, more generally, support for ranges. Although support for ranges sounds fairly straight forward, it turns out to be not to be that simple, primarily algorithms operating on ranges are generally expect to also yield ranges but often it isn't clear which of the possible ranges is desired. The apporach for range support consists of two parts: Ranges are required to provide `begin()` and `end()` functions yielding suitable iterators and algorithms support some form of indication on what the result should be to support construction of suitable ranges.

Several problems are introduced from the choice of using one operation to access the data associated with a position. With the current STL data associated with a position is accessed using `operator*()` or operations defined in terms of `operator*()` possibly combined with other operation, i.e., `operator->()` and `operator[]()`. An immediately problem is that it can't be distinguished whether the algorithm tries to read or write a value at a position making it hard to deal with sequences not backed by values in memory. Using only one operation requires different iterator types to deal with immutable and mutable versions of a sequence leading to `const_iterator` and `iterator` types associated with many containers and the tricky interactions between these. Folding the operation to obtain a value at a position with the iterator also means that it requires different iterator types to access different fields of value, e.g., the key and the value part of sequence obtained from an associative container. The approach to address all of these problems consiste of splitting the abstraction used to iterate over a sequence into two components: a cursor for the positioning and a property map to access a specific property at a given position.

Although the STL algorithms are meant to operate on efficiently on all sort of sequences, this isn't really the case. Two examples of sequences lacking efficient support are C-style strings and actual input sequences like a sequence of values read from an external source. In both case, the problem is providing a suitable indicator of the end of the sequence. For neither of these examples the end is really known and a typical approach to address this is to implement the comparision of iterators as a two stage process: first determine if each of the iterators is an indicator for the end and then to compare the flags thus obtained. If it were statically known that one of the iterators is an indicator for the end it would suffice to look at the actively moving iterator. The approach to deal with this is to allow different types for the begin and the end of a sequence. 

There is another issue related to the end of sequences: Several algorithms take multiple sequences as argument but only for the first sequence an end iterator is specified. This opens an easy opportunity for out of sequence accesses and prevents an easy to limit sizes of ranges. The approach to deal with this is require end iterators for all sequences, not just for the first sequence.

The discussion below gives more details and examples for the problems mentioned. It also gives a thorough discussion on what is changed and discusses the impact of these changes.

When updating a library interface of a library an important choice is whether the new interface should be source or even binary compatible to the existing interface. For this discussion it is assumed that source compatibility to the existing interface isn't essential and the resulting algorithm interfaces will deviate in a small but significant way (end iterators are always required). To avoid confusion between the current STL algorithms and the new algorithms and to provide a migration path to the use of the new algorithms the new algorithms can be defined a separate namespace. In the article to namespace `kuhl` is used for the new algorithms (I could have used my name `kühl` or its correct transcription `kuehl` but I doubt many people can type the former or pronounce the latter in a reasonable way).

There is an obvious migration path and it may be possible to avoid the source compatibilities. What is more important is that classes using the current concepts to interact with the algorithms can be supported to obtain the currently provided functionality. To use additional features introduced by the changes in the concepts it may be necessary to provide additional facilities, primarily to provide some traits.

Although many of the features can be implemented with C++ 2003, the implementation would be a lot bigger and also require the definition of additional traits. Thus, this article assumes that C++2011 features can be used. The necessary features are primarily variadic templates, `decltype()`, and new-style function declarations. In some cases there may be a performance impact if r-value references are not supported.

# Problems

## Ranges

## Multiple Properties

## Iterator vs. Const Iterator

## Proxy Sequences, i.e., Reading vs. Writing

## Heterogeneous Iterators

## Limited Output Sequence

## Segmented Sequences

## Members vs. Non-Members

# Cursors and Property Maps

## Cursor: Position

## Property Map: What Data to Access

## Iterator: Combination of Cursor and Default Property Map

# Proposed Concepts

## Cursors
1. Position
1. Single Pass Cursor
2. Multi Pass Cursor
3. Bidirectional Cursor
4. Random Access Cursor

## Property Maps
1. Readable Property Map
2. Writable Property Map
3. Read/Write Property Map
4. Lvalue Property Map
5. Movable Property Map

## Ranges

## Function Objects

# Implementation Details

## Combinatorial Explosion of Algorithm Interfaces?

## Most General Implementation

## Fundamental vs. Composite Algorithms

# Algorithms

# Other Work

## Boost's Iterator Adaptors

## Andrei Alexandrescu's Ranges