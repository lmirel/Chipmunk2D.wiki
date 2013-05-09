### Implementing your own chipmunk physics debug renderer but includes are clashing/giving undeclared.

I ran into this issue, just be sure that in your renderer you do include chipmunk_private.h **before** every other header include, including its own file.
