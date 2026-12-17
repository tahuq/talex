# talex design notes

These design notes explain why talex keeps its cdata lint report sorted, small and free of runtime dependencies.

Goal: cdata lint for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- An XML declaration's encoding must match the actual bytes, so this case is handled explicitly.
