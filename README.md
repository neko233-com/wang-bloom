# wang-bloom

English | [简体中文](README-CN.md)

Bloom filter sized from expected capacity and false-positive rate; add/contains and FPR estimate.

- 2026-12-19: expanded surface, VM/native regression green.


Use `const f = Bloom.New(100, 0.01);` and owning instance methods `f.Add(key)`, `f.AddMany(keys)`, `f.Reset()`. The function-style borrowed mutators are replaced because mutable borrowed Filter return is not ownership-safe. `Bloom.Contains(f,key)` and `Bloom.Union(a,b)` remain read-only; incompatible dimensions or hash count return a fresh copy of the first operand. Capacity above the Int32 indexing domain asserts before allocation. False positives are expected.
