---
{"dg-publish":true,"permalink":"/ldc-s-karpachy-kb/wiki/concepts/qkv-computation/","dg-note-properties":{}}
---

# QKV Computation

In the **[[LDC's Karpachy KB/wiki/concepts/Self-Attention\|Self-Attention]]** mechanism, inputs are projected into three distinct vectors: **Queries (Q), Keys (K), and Values (V)**.

## Methods of Computation
Different papers explore different approaches to generating these projections:

1. **Standard Linear Projection**: Originally proposed in **[[LDC's Karpachy KB/wiki/sources/attention_is_all_you_need\|attention_is_all_you_need]]**, it uses three separate linear transformations (weight matrices) for Q, K, and V. Mathematically, for an input matrix $I$, this is $Q = W^q * I$, $K = W^k * I$, and $V = W^v * I$ where the $W$ matrices are the learned parameters (Source: **[[LDC's Karpachy KB/wiki/sources/hung_yi_lee_self_attention\|hung_yi_lee_self_attention]]**).
2. **Neural Network Projection**: Proposed in **[[LDC's Karpachy KB/wiki/sources/neural_attention_qkv\|neural_attention_qkv]]**, this approach replaces linear transformations with a Multi-Layer Perceptron (MLP) to capture non-linear relationships and enhance expressive power.
3. **Shared Weight Projection**: Proposed in **[[LDC's Karpachy KB/wiki/sources/shared_weight_self_attention\|shared_weight_self_attention]]**, it utilizes a single shared weight matrix to compute Q, K, and V, massively reducing the parameter count (by over 66% in the attention block) while maintaining competitive performance.
