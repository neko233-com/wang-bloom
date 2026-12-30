# wang-bloom

[English](README.md) | 简体中文

根据预期容量与误判率定容的 Bloom filter；支持 add/contains 与 FPR 估算。

- 2026-12-19：扩展 API 面，VM/native 回归通过。


使用 `const f = Bloom.New(100, 0.01);` 与实例方法 `f.Add(key)`、`f.AddMany(keys)`、`f.Reset()` 安全修改所有者。只读查询与 Union 保留函数接口；尺寸或哈希次数不一致时 Union 返回首个过滤器的独立副本。超过 Int32 下标上限在分配前拒绝。
