# STL 2.0

STL is a great library which demonstrated an entirely new approach to programming. For simple uses it tends to work very well but when things become any more complex it quickly becomes a lot hard to use STL. This article identifies problematic areas within STL and proposes approaches to solve them. It also describes how implementation problems with the proposed solutions are overcome.

# Introduction

## Scope of the Discussion
* STL: system of concepts and algorithms implemented in terms of these concepts
* Role of Data Strucuters

## Generic Programming

## Mission Statement

## Examples of Problems

# Problems

## Ranges

## Multiple Properties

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