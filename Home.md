# Description

`ABA Cache` is experimentation of "[Writing a doubly linked list in Rust is easy](https://www.reddit.com/r/rust/comments/7zsy72/writing_a_doubly_linked_list_in_rust_is_easy/)", and applying that as Cache.  And of course, it is a chance to take my Rust ability up... :D 

First implementation is LRU Cache, inspired by "[LRU Cache](https://github.com/jeromefroe/lru-rs)".  With linked list implementation replace by using "[Slab](https://github.com/carllerche/slab)", the spirit is as much as possible to not use unsafe rust, use it only when necessary.

Next I'd like to take this project ahead that it can provide the functionality as close as possible to "[BigCache](https://github.com/allegro/bigcache)"
