# MapReduce Graph Out-Degree Counting 

This repository contains my implementation of a **MapReduce program** that counts the **out-degree of each vertex** in a graph.  
The assignment is part of the **Introduction to Big Data Systems** course at Tsinghua University.

## Language
- Java


## Overview

This assignment implements a **MapReduce program** to compute the **out-degree** of each vertex in a directed graph.  

**Out-degree**: The number of edges originating from a vertex.

Example:

Edges: `(1,2) (1,3) (2,3) (1,3)`  
Out-degree: `out-degree(1)=3, out-degree(2)=1, out-degree(3)=0`  
Duplicate edges count as separate edges.


**Implement MapReduce program to count out-degree**.
 
**Implement a MapReduce program to find top-k vertices with the largest out-degree**:
 

---


## Input Description

The input data consists of a list of directed edges, each represented as a line in the format:

a u v w



Where:  
- `u` is the source vertex  
- `v` is the destination vertex  
- `w` is the edge weight (not used for this task)  

---

## Design and Idea

The MapReduce job is composed of three main components: **Mapper**, **Combiner**, and **Reducer**.

### Mapper Phase

- Each mapper reads a portion of the graph data.  
- For every edge, it extracts the source vertex `u` and emits a key–value pair `(u, 1)` indicating one outgoing edge from vertex `u`.  
- This enables parallel counting of outgoing edges across multiple nodes.

### Combiner Phase

- Applied locally on each mapper node before the shuffle phase.  
- Aggregates all intermediate pairs with the same key (vertex) within that node and computes a partial sum.  
- This optimization significantly reduces the amount of data transferred through the network, since only aggregated counts are sent to reducers.

### Reducer Phase

- Reducers receive all values associated with the same vertex key from multiple mappers.  
- Each reducer sums these values to obtain the total number of outgoing edges for that vertex.  
- The final output is a set of key–value pairs `(vertex, out-degree)` representing the out-degree of each vertex in the graph.

---

## Execution and Results

The program was executed on a Hadoop cluster using two datasets:

- **case1**: 9 vertices, 100 edges  
- **case2**: 999,986 vertices, 10,000,000 edges  

- For **case1**, the program produced correct out-degree counts matching the sample output.  
- For **case2**, the job successfully processed 10 million edges, generating over 400,000 vertices with non-zero out-degree, and completed without errors.

---

## Discussion

This implementation demonstrates how the MapReduce model efficiently handles large-scale graph computations:

- **Mapper** enables parallel processing of edge data.  
- **Combiner** minimizes shuffle overhead by performing local aggregation.  
- **Reducer** consolidates all partial results to produce global out-degree counts.  

Overall, the program effectively leverages Hadoop’s distributed processing capabilities to compute vertex out-degrees on massive datasets while ensuring **scalability**, **simplicity**, and **fault tolerance**.


## Environment

- Hadoop binaries located at `/hadoop/bin/`  
- Optional: Add to PATH:

```bash
export PATH=/hadoop/bin/:$PATH
