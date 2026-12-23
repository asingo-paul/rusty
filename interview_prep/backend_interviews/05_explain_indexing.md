# Explain indexing

Try to answer aloud for one or two minutes before reading on.

## Model answer

An index is an extra structure, usually a B-tree, that finds rows without reading the whole table. It makes reads faster and writes slower, and needs space. I index columns used to filter, join and sort, and confirm with `EXPLAIN ANALYZE`. In a combined index, the column order matters.

## Points to mention

- B-tree
- Cost for writes
- Column order

## Likely follow-up questions

- Why might the database ignore an index?
- What is a covering index?

## My version

_Write your own answer, with an example from one of your projects._
