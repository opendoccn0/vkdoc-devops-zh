# 加载数据

当你使用 `COPY INTO` 命令将数据加载到 Snowflake 时，元数据会被跟踪并存储 64 天。这包括为每个加载的数据文件记录的多个字段，例如文件名、文件大小以及文件中的行数。有关完整列表，请参阅官方 Snowflake 文档： [`https://docs.snowflake.com/en/user-guide/data-load-considerations-load.html#load-metadata`](https://docs.snowflake.com/en/user-guide/data-load-considerations-load.html%2523load-metadata)。

这些元数据不仅对于了解哪些文件在何时被加载非常有用，而且还能防止相同的数据文件被多次加载。

在某些环境中，你对交付给你的数据文件的控制可能有限。在这种情况下，你可能无法保证数据文件在加载后不会被归档。此外，有时相同的文件可能会被错误地再次交付到暂存区。在这些情况下，你无需担心编写防御性代码来检查这一点。如果你在过去 64 天内加载过该文件，Snowflake 会直接忽略它。Snowflake 会计算并存储所有加载记录的整体 MD5 校验和。该校验和存储在加载元数据中，随后被用于防止在 64 天窗口内重新加载重复文件。

当然，你可以覆盖此行为，这在测试时非常有用。想象一下，你想反复重新加载同一个文件来测试端到端流程。在这种情况下，你可以使用 `FORCE` 复制选项来覆盖默认行为。

