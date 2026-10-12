# Rendering

## How to run

Write a .scene file. Examine the provided .scenes and model your file on them.

Some options will lie under the 'lofi' and 'hifi' sections. This are respectively the rendering specs for tests and the final image.

To run a test:

```
$ python tracer.py -d yourscene.scene
```

and wait. The rendered image will be in the `tests` folder under the name `out.png`, along with some other useful images.

To run the full render, just omit the `-d` option. The results will still be saved in `tests`.

## Multiprocessing

The raytracer is multicore. It partitions the viewport in chunks, then partitions again the list of chunks to distribute them to processes. By default, 4 processes are created. This number can and should be changed with the option `-jN`. 

Best results should arise when the number of processes equals the number of cores of the machine, or that number minus one. However, your mileage may vary - experiment with different values of `-j` and see what works best for you. It's entirely possible you don't get any speedup from multiprocessing; in that case use `-j1` to avoid overhead.

Gains might be modest. As an example, a 4 min render on single core runs in ~2 min 40 seconds using 7 cores on my 8 cores laptop.

## Command line usage

`tracer.py` accepts the following command line options:

* `-d`: run test (render with [lofi] settings)
* `-o` or `--no-bs`: a shortcut for the `--no-display`, `--no-shuffle`, `--no-graph` options. Disables all gadgets to concentrate on performance. Useful for heavy renders.
* `--no-display`: do not open matplotlib preview window. This is a **huge improvement** in speed for large images.
* `--no-shuffle`: do not shuffle pixels before chunking. This, in practice, means that instead of being rendered as a gradually densening cloud, the image is raytraced progressively in linear chunks (though the order of the chunks themselves is still shuffled). The end result is identical, but with shuffling the preview window might give an idea of the render sooner. However, **disabling shuffling** provides a nice speed improvement for larger images, because: 1) copying rendered data to the large final image buffer is much faster if it's contiguous
2) per chunk, the raytracer performs full calculations relative to an object (disc, horizon, etc) if and only if at least one ray of it its the object. So, if chunks are actually contiguous, there is a certain probability that some of them will never hit certain objects and many computations will be skipped. Shuffled chunks almost surely hit every object in the scene.
* `-jN`: use N processes (tip: use N = number of cores). Default is 4.
* `--no-graph`: By default Starless generates a matplotlib schematic graph, `graph.png`, of the sizes and position of the black hole, the accretion disc and the camera projected on the z-x plane (this is still a work in progress, and not complete). This option disables the generation of the graph.
* `-rXxY`: set resolution manually (overriding .scene file directives). Format resolution as `-r640x480`.
* `-cN`: set size of chunks in pixels (default: 9000). The only two settings you should try are `-c2000` and `-c9000`. Smaller chunk size has more python overhead; but more chance of fitting in smaller and thus faster caches.

The (single) scene filename can be placed anywhere on the command string, and is recognized as such if it doesn't start with the `-` character. If omitted, `scenes/default.scene` is rendered.
