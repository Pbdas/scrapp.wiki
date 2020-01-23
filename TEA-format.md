# The TEA file format
SCRAPP produces output in the Tree Edge Annotation (TEA) format. The following page defines this format in detail.

## Intention
The TEA file format aims to provide the possibility to simply and succinctly assign an arbitrary number of human and machine readable values to edges in a given tree.

## Description
TEA uses the JSON syntax.

The basic structure of a TEA file has two mandatory key-value pairs: the tree, and the list of per-edge annotations which themself are nested within a list of samples. This allows the user to specify multiple separate annotations for one tree in a single file.

### "tree"
This key is followed by a single string specifying a single tree in
NEWICK syntax. The tree must include edge IDs in curly brackets, for
each edge.
The edge ID numbering starts from zero and enumerates the edges in post-order from the (virtual) root
of the tree.
If the tree is unrooted, the virtual root is set as the top level trifurcation.
We define the order of the post-order traversal as leftmost-subtree first, from the perspective of the NEWICK string. 

### "views"
This is a key-value set of individual views of the tree, where each key specifies the name, and its corresponding value is a `view` on the tree. A `view` is a container holding a collection of per-edge annotation values: the `"annotation":{...}` key-value pair.

As an example (as it is in the example below), a `view` may be
the species count data from the phylogenetic placement of a metagenomic sample.

Each `view` **must** contain an `"annotation":{...}` key-value pair.

Additionally, a `view` may contain the following optional fields:
* `type`: a string describing the type of the given `view`. (this may be useful for grouping similar views into one)

#### "annotation"
This object contains the per-edge annotation information objects. This object is not required to be complete; edges of the tree may be absent and the order within this collection does not matter.

Each per-edge object is indexed by the number of the edge this annotation refers to.

The fields and structure within an annotation object is completely free for the user to decide.

### "meta"
This is an optional (but highly recommended) field intended to contain information about the origin of the file. As such it contains a "invocation" field specifying the command line invocation that produced the file.

### "version"
This is a mandatory field specifying which version of the TEA format the file uses.

## Example
This example shows (in redacted form) how the file may look as produced by SCRAPP. The tree is specified, along with two separate metagenomic views from which the underlying phylogenetic placement information originates. Each sample contains a list of per-edge annotations telling us the results of the species delimitation(s). Here, "count" refers to the inferred species count.

```python
{
  "tree": "((A:0.2{0},B:0.09{1}):0.7{2},C:0.5{3}){4};”,

  "views": {
    "leaf_emerging": {
      "type": "",
      "annotation": {
        0:{
          "count_average": 32.1,
          "count_median": 30.0,
          "count_stdev": 14.9,
          "null_score_average": 748.93,
          "null_score_stdev": 2.27e-13,
        },
        1:{"count_average": 1, ...},
        4:{"count_average": 2, ...},
      }
    },
    "leaf_growth": {
      "type": "",
      "annotation": {
        ...
      }
    }
    ...
  },

  "meta": {
    "invocation": "./scrapp.py ..."
  },
  "version": "0.1.0",
}

```