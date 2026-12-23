# What are smart pointers?

A smart pointer is a type that acts like a pointer and also does extra work, such as owning the data, counting users or controlling access.

`String` and `Vec` are smart pointers in a broad sense: they own heap data and free it.

Choose by asking two questions: how many owners are there, and do I need to change data that is shared?
