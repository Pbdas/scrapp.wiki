# The TEA file format
SCRAPP produces output in the Tree Edge Annotation (TEA) format. The following page defines this format in detail.

## Intension
The TEA file format aims to provide the possibility to simply and succinctly assign an aritrary number of human and machine readable values to edges in a given tree.

## Description
TEA uses the JSON syntax.

The basic structure of a TEA file has two mandatory key-value pairs: the tree, and the list of per-edge annotations which themself are nested within a list of samples. This allows the user to specify multiple separate annotations for one tree in a single file.

### "tree"
This key is followed by a single string specifying a single tree in newick syntax. The tree must include edge IDs in curly brackets, for each edge, starting from zero and in post-order from the (virtual) root of the tree.

### "samples"
This key is followed by a list of sets of annotations (here individually refered to as "sample").

Each sample must contain the following key-value pairs:
* "name": a unique string identifying the sample
* "annotation": a list containing the per-edge annotations

Optionally, a sample may include the "type" key-value pair, which can be used to group samples together.

#### "annotation"
This list contains the per-edge annotation information objects. This list is not required to be complete; edges of the tree may be absent and the order does not matter.

Each per-edge object must have a "edge"-field specifying the edge of the tree this annotation refers to.

Any other fields are completely free for the user to choose.

### "meta"
This is an optional (but highly reccomended) field intended to contain information about the origin of the file. As such it contains a "invocation" field specifying the command line invocation that produced the file.

### "version"
This is a mandatory field specifying which version of the TEA format the file uses.


## Example
This example shows (in redacted form) how the file may look as produced by SCRAPP. The tree is specified, along with two separate metagenomic samples from which the underlying phylogentic placement information originates. Each sample contains a list of per-edge annotations telling us the results of the species delimitation(s). Here, "count" refers to the infered species count.

```
{
  "tree": “((A:0.2{0},B:0.09{1}):0.7{2},C:0.5{3}){4};”,

  "samples": [
    { "name": "leaf_emerging",
      "type": "",
      "annotation": [
        { "edge": 0,
          "count_average": 32.1,
          "count_median": 30.0,
          "count_stdev": 14.9,
          "null_score_average": 748.93,
          "null_score_stdev": 2.27e-13,
        },
        {"edge":1,"species_count": 1, ...},
        {"edge":4,"species_count": 2, ...},
      ]
    },
    { "name": "leaf_growth",
      "type": "",
      "annotation": [
        ...
      ]
    }
    ...
  ],

  "meta": {
    "invocation": "./scrapp.py ..."
  },
  "version": "0.0.1",
}

```