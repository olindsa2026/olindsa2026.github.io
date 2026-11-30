---
title: "Oral Quiz 2"
toc_sticky: true
published: true
---

## Problem 1: Binary Search Trees

* Draw a picture of a binary search tree and explain how, given a query element, you would determine whether that element is in the tree.
* What does it mean for a binary tree to be balanced?  Given a balanced binary search tree, what is the runtime of testing whether the tree contains a particular element?
* Name one algorithm for maintaining balance in a binary search tree.

## Problem 2: Dynamic Programming

> Describe how you would solve the 0-1 Knapsack problem using dynamic programming.
>
> In the 0–1 Knapsack problem, we are given a set of items, each with a weight and a value.  We seek to determine which items to include in a collection so that the total weight is less than or equal to a given limit and the total value is as large as possible.
>
> Please note that the items are indivisible; we can either take 0 or 1 of a given item (0-1 property). For example,
>
> Input:
>  - value = [ 20, 5, 10, 40, 15, 25 ]
>  - weight = [ 1, 2, 3, 8, 7, 4 ]
>  - W = 10
>
> Output: Knapsack value is 60 value = 20 + 40 = 60 (weight = $1 + 8 = 9 < W$)
{: .notice--success}

## Problem 3: K-D tree concepts

>
> Below is a k-d tree created from the following set of points.
> $x_1 = (0, 5), x_2 = (-4, 2), x_3 = (6, 4), x_4 = (2, 0), x_5 = (-3, -3), x_6 = (9, 1), x_7 = (4, 1), x_8 = (3, 8)$.
> The top visualization shows the points with the splits, and the bottom visualization shows the tree structure.
> 
> Show how you the search process would work when finding the nearest neighbor of the query point $x_q = (3, 0)$.
> 
>    <div id="plot" style="background-color: lightgreen; width: 600px; margin: 0 auto;">
>    <script>
// Define the points
const points = {
    x1: [0, 5],
    x2: [-4, 2],
    x3: [6, 4],
    x4: [2, 0],
    x5: [-3, -3],
    x6: [9, 1],
    x7: [4, 1],
    x8: [3, 8],
};
// Extract x, y, and labels
const xs = Object.values(points).map(p => p[0]);
const ys = Object.values(points).map(p => p[1]);
const labels = Object.keys(points);
// Create the scatter plot trace
const data = {
    x: xs,
    y: ys,
    name: "points",
    text: labels, // optional: subscript style
    mode: 'markers+text',
    textposition: 'top center',
    marker: { size: 10, color: 'blue' },
    type: 'scatter'
};
const query = {
    x: [3],
    y: [0],
    name: "query",
    text: 'xq', // optional: subscript style
    mode: 'markers+text',
    textposition: 'top center',
    marker: { size: 10, color: 'purple' },
    type: 'scatter'
};
const layout = {
    title: 'k-D Tree',
    autosize: false, // prevent Plotly from resizing layout dynamically
    width: 600,
    height: 600,
    xaxis: {
        title: 'x',
        scaleanchor: 'y',
        scaleratio: 1,
        range: [-5, 10],
        fixedrange: true
    },
    yaxis: {
        title: 'y',
        scaleanchor: 'x',
        scaleratio: 1,
        range: [-5, 10]
    },
    shapes: [
            {
                type: 'rect',
                xref: 'x',
                x0: 2.5,
                y0: -4,
                x1: 2.5,
                y1: 10,
                opacity: 1.0,
                line: {
                    width: 2,
                    color: '#ff0000'
                }
            },
            {
            type: 'rect',
            xref: 'x',
            x0: 10,
            y0: 3,
            x1: 2.5,
            y1: 3,
            opacity: 1.0,
            line: {
            width: 2,
            color: '#ff00ff'
            },
        },
        {
            type: 'rect',
            xref: 'x',
            x0: -5,
            y0: 1,
            x1: 2.5,
            y1: 1,
            opacity: 1.0,
            line: {
                width: 2,
                color: '#ff00ff'
            }
        },
        {
            type: 'rect',
            xref: 'x',
            x0: -1,
            y0: -4,
            x1: -1,
            y1: 1,
            opacity: 1.0,
            line: {
                width: 2,
                color: '#0000ff'
            }
        },
        {
            type: 'rect',
            xref: 'x',
            x0: -2,
            y0: 10,
            x1: -2,
            y1: 1,
            opacity: 1.0,
            line: {
                width: 2,
                color: '#0000ff'
            }
        },
        {
            type: 'rect',
            xref: 'x',
            x0: 4.5,
            y0: 10,
            x1: 4.5,
            y1: 3,
            opacity: 1.0,
            line: {
                width: 2,
                color: '#0000ff'
            }
        },
        {
            type: 'rect',
            xref: 'x',
            x0: 6.5,
            y0: -4,
            x1: 6.5,
            y1: 3,
            opacity: 1.0,
            line: {
                width: 2,
                color: '#0000ff'
            }
        }
    ]
};
Plotly.newPlot('plot', [data, query], layout);
>    </script>
>    </div>
>
> <p></p>
>    <div class="mermaid">
flowchart TB
    R["x ≤ 2.5?"] -->|yes| L
    R -->|no| R1
    L["y ≤ 1?"] -->|yes| LL
    L -->|no| LR
    LL["x ≤ -1?"] -->|yes| x5["x5 = (-3, -3)"]
    LL -->|no| x4["x4 = (2, 0)"]
    LR["x ≤ -2?"] -->|yes| x2["x2 = (-4, 2)"]
    LR -->|no| x1["x1 = (0, 5)"]
    R1["y ≤ 3?"] -->|yes| RL
    R1 -->|no| RR
    RL["x ≤ 6.5?"] -->|yes| x7["x7 = (4, 1)"]
    RL -->|no| x6["x6 = (9, 1)"]
    RR["x ≤ 4.5?"] -->|yes| x8["x8 = (3, 8)"]
    RR -->|no| x3["x3 = (6, 4)"]
>    </div>
{: .notice--success}

## Problem 4: Hash Table Code

Here is an implementation of a hash table in Kotlin (functions unrelated to the question have been removed).  Please explain the following.
* Under what conditions does the ``rehash`` function get called?
* Why is it a good idea to occasionally rehash?
* What does each line of the ``rehash`` function do?

```kotlin
/**
 * Represents a mapping of keys to values.
 * @param K the type of the keys
 * @param V the type of the values
 */
class AssociativeArray<K, V> {
    // the number of elements in the associative array
    private var n = 0
    // keeps track of which element in ``primeList`` corresponds to the current number of buckets
    private var mIndex = 0
    // a list of prime numbers to use for the number of buckets as the hash table is increased in size.
    private val primeList = mutableListOf(53, 97, 193, 389, 769, 1543, 3079, 6151, ...)
    // stores an association list for each bucket
    // Note: MutableList(n) { v } creates a MutableList of size n with the element v repeated n times.
    private var buckets = MutableList(primeList[mIndex]) { AssociationList<K, V>() }

    /**
     * Insert the mapping from the key, [k], to the value, [v].
     * If the key already maps to a value, replace the mapping.
     */
    operator fun set(k: K, v: V) {
        if (n == 3*m()) {
            rehash()
        }
        val bucket = h(k)
        if (k !in buckets[bucket]) {
            n++
        }
        buckets[bucket][k] = v
    }

    /**
     * Increase the size of the hash table and rehash all existing elements
     */
    private fun rehash() {
        mIndex++
        // Note: MutableList(n) { v } creates a MutableList of size n with the element v repeated n times.
        val newBuckets = MutableList(primeList[mIndex]) { AssociationList<K, V>() }

        for (bucket in buckets) {
            for ((k, v) in bucket.keyValuePairs()) {
                newBuckets[h(k)][k] = v
            }
        }
        buckets = newBuckets
    }

    /**
     * @return the number of elements stored in the hash table
     */
    fun size(): Int {
        return n
    }

    /**
     * @return the full list of key value pairs for the associative array
     */
    fun keyValuePairs(): List<Pair<K, V>> {
        // implementation commented out
    }

    /**
     * The hash function using the division method
     * @param k the key to hash
     * @return the hash bucket
     */
    private fun h(k: K): Int {
        return k.hashCode().mod(m())
    }

    /**
     * @return the number of buckets in the hash map
     */
    private fun m(): Int {
        return primeList[mIndex]
    }
}

/**
 * Stores a set of key value pairs using an association list
 */
interface AssociationList<K, V> {
    /**
     * @return true if [k] is a key in the associative array
     */
    operator fun contains(k: K): Boolean

    /**
     * @return the value associated with the key [k] or null if it doesn't exist
     */
    operator fun get(k: K): V?

    /**
     * Insert the mapping from the key, [k], to the value, [v].
     * If the key already maps to a value, replace the mapping.
     */
    operator fun set(k: K, v: V)

    /**
     * @return the full list of key value pairs for the association list
     */
    fun keyValuePairs(): List<Pair<K, V>>
}
```
