# To-follow queue (BFS)

Internal queue of links discovered inside already processed sources. Populated automatically at step 7 of the pipeline (see METHODOLOGY.md §4).

Format:

```
- <URL>
  parent: <source-id>
  anchor: "<anchor text>"
  predicted_relevance: X/5
  depth: N
  status: queued | fetched | rejected
  note: (optional) why it's important
```

## Queue

<!-- empty -->

## Done

<!-- empty -->
