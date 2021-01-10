In this tutorial we will see how to add front-end support for a new tensorflow operation in Athos.

Say we want to implement [tf.math.sin](https://www.tensorflow.org/api_docs/python/tf/math/sin).
First we write a unit test case to test that and place it in test_sin.py in Athos/tests/tf/unittests directory.

```python
import tensorflow as tf
import numpy as np

import pytest

import sys
import os

# Athos DIR
sys.path.append(os.path.join(os.path.dirname(__file__), "..", "..", ".."))
from tests.utils import Config, Compiler, assert_almost_equal

def test_sin(test_dir, backend):
    graph = tf.Graph()
    a_inp = np.single(np.random.randn(2,2))
    with graph.as_default():
        a = tf.compat.v1.placeholder(tf.as_dtype(np.single), shape=a_inp.shape, name="a")
        output = tf.math.sin(a, name="output")
    with tf.compat.v1.Session(graph=graph) as sess:
        expected_output = sess.run(output, feed_dict={a: a_inp})

    config = Config(backend).add_input(a).add_output(output)
    compiler = Compiler(graph, config, test_dir)
    mpc_output = compiler.compile_and_run([a_inp])
    assert_almost_equal(tf_output=expected_output, mpc_tensor=mpc_output, precision=2)
    return
```
From the Athos/tests directory when we run ```pytest -rs . -k "test_sin" --backend="CPP"``` we see that this test fails with the following output:

```python
    def generateASTForNode(graph, curNode, dictNodeNameToOutVarStr, extraNodeInfoDict):
        curNodeOp = curNode.getOp()
        ast = None
>       func = getattr(TFNodesAST, curNodeOp)
E    AttributeError: type object 'TFNodesAST' has no attribute 'Sin'

../../TFCompiler/ProcessTFGraph.py:
```
This tells us that the 'Sin' method is missing from the TFNodesAST class and so we will add that. In TFCompiler/TFNodesAST.py we add the following to the TFNodesAST class:
```
def Sin(graph : Graph.Graph, curNode : Graph.Node, dictNodeNameToOutVarStr : dict, extraNodeInfoDict : dict):
		inputsRef = curNode.getInputsRef()
		assert(len(inputsRef)==1)
		return (None, { curNode.getName() : AST.Func(TFNodesAST.getOperatorsIdx('sin'), AST.ID(dictNodeNameToOutVarStr[inputsRef[0]]))})
```
This method expects the following input:
graph -  the computation graph
curNode - the current node being compiled
dictNodeNameToOutVarStr - a mapping between node names and their output variables (eg: "input" -> "J0"). These variables are part of the generated program and there will be a corresponding variable for each node in the computation graph.
