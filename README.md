# blitzkit

A graphics engine built in Rust.

It's on crates.io and anyone, including you, can build with it. Add it to a
project and you get a window, a renderer and a physics step. The basics, basically. After that it's up to you. Be creative!

I hand built this engine, and I built my versions of pong and snake using it. After those two I started working with AI to take it further. Most of the 3d mechanics were already there. (Thanks past me)

```
cargo add blitzkit
```

There's a guide at [blitzkit.jva.lol](https://blitzkit.jva.lol). Crate docs are on [docs.rs](https://docs.rs/blitzkit). This repo is the whole project around the engine. The core of the engine itself is in its own repo, [blitzkit](https://github.com/jvalol/blitzkit), there's an arcade for demonstrations, and fuller implementations in games.

These are a few games demonstrating it.

![Thirteen frames in a grid: a tower of wooden blocks, balls on green cloth, dominoes in a spiral, one candle in a dim room, a marble on a tilted slab, three doors with a lit prize, pong, pool table and cue, lit panels down a dark hall, the checked tunnel, snake, a Van Gogh cut into sliding tiles, and a tetromino well](https://raw.githubusercontent.com/jvalol/blitzkit/main/media/games.png)

- [blitzkit](https://github.com/jvalol/blitzkit) the engine, a wrapper around wgpu.
- [xanadu](https://github.com/jvalol/xanadu) the building the games stand in.
- [pong](https://github.com/jvalol/pong) the first game on it.
- [snake](https://github.com/jvalol/snake) the second.
- [tessera](https://github.com/jvalol/tessera) the third.
- [marble](https://github.com/jvalol/marble) the first one in 3D.
- [slider](https://github.com/jvalol/slider) a tunnel you fly through, aiming for rings.
- [starry](https://github.com/jvalol/starry) Van Gogh's Starry Night. A tile game.
- [lantern](https://github.com/jvalol/lantern) a maze game in a dark environment. It's got a map and you have candles and sconces to light the way.
- [securitysweep](https://github.com/jvalol/securitysweep) an open yard with four lights and a few lasers sweeping for security. Make it to the other side without getting caught!
- [carom](https://github.com/jvalol/carom) a game of marbles.
- [poolhall](https://github.com/jvalol/poolhall) a game of pool.
- [cairn](https://github.com/jvalol/cairn) a tower of blocks to take apart one at a time.
- [cascada](https://github.com/jvalol/cascada) dominoes to stand up and push over. It starts with a yin yang pattern, but you can stand up any other dominoes.
- [monty](https://github.com/jvalol/monty) classic monty hall demonstration.

Enjoy xanadu with `cd xanadu && cargo run --release`, or go
straight to one of the games.

You can run examples with e.g. `cd blitzkit && cargo run --release --example tunnel`
Or you can run a game with e.g. `cd games/cascada && cargo run --release`

Each game is its own repo. Many have corresponding examples in `blitzkit`.

## Getting set up

Run it yourself

```
git clone https://github.com/jvalol/blitzkit-project.git
cd blitzkit-project && ./play
```

`./play` installs Rust if it is not there, after asking first, clones the
engine and every game, builds them, and walks you in. The clones
are shallow, so it is about a hundred megabytes rather than seven hundred, and
`git fetch --unshallow` in any of them gets the history back. On Linux it
names the packages the machine needs and leaves those to you, since they want
sudo.

To build on the engine instead, `cargo add blitzkit`. Rust 1.90 or newer.

`./check-all` tests and lints every crate in dependency order, then runs
`./check-tunnel`.

`./push` pushes every repo that has work, engine first, and refuses to start
if any of them has uncommitted changes. A change often lands in two repos at
once, and pushing them one at a time by hand is how one gets left behind.

`./sign-all` is the same idea for copy. Every string ships signed, a push
stops at the first repo holding one that is not, and this walks all of them
in one reading and commits each signature as it goes.

Cutting a release is `./release <version>`, and [RELEASING.md](RELEASING.md)
says why it is a script.

## Demos

The engine carries its own, run from the `blitzkit` folder.

```
cargo run --release --example teapot
```

![The Utah teapot in white, spout to the left and handle to the right, lit from
above and casting a teapot shaped shadow](https://raw.githubusercontent.com/jvalol/blitzkit/main/media/teapot.png)

The Utah teapot, from the control points Martin Newell measured off a real one
in 1975. Thirty-two Bezier patches, each one a formula the engine tessellates
rather than a model file it loads.

![The same teapot in glass, its far wall, the underside of its lid and its
handle all showing through the near wall](https://raw.githubusercontent.com/jvalol/blitzkit/main/media/teapot-glass.png)

Turn it translucent by pressing T.

```
cargo run --release --example klein
```

![A Klein bottle drawn as a wire mesh, its neck curving over and back down into
its body, casting a lattice shadow on the floor](https://raw.githubusercontent.com/jvalol/blitzkit/main/media/klein.png)

A Klein bottle.

![The same bottle in glass, the neck visible carrying on down inside the body
after it passes through the wall](https://raw.githubusercontent.com/jvalol/blitzkit/main/media/klein-glass.png)

Press M to make it solid. Press T to make it translucent.

```
cargo run --release --example tunnel
```

![Looking down a tunnel of dark and light checks receding to a vanishing point,
with a gold ring hanging off centre partway down it](https://raw.githubusercontent.com/jvalol/blitzkit/main/media/tunnel.png)

Fly down the inside of a surface. There are rings you can aim for while flying, but you don't have to. It's just a game after all.

```
cargo run --release --example chain
```

![A heavy grey ball on a chain of sixteen beads hanging over a grey floor, with a tan brick wall to its right half knocked down, loose blocks lying out across the floor and the standing part leaning](https://raw.githubusercontent.com/jvalol/blitzkit/main/media/chain.png)

Play with a ball on a chain.

```
cargo run --release --example knot
```

![A brass trefoil knot turning over a grey floor, its three crossings clear of each other and its shadow falling as three overlapping loops](https://raw.githubusercontent.com/jvalol/blitzkit/main/media/knot.png)

A trefoil knot, swept as a tube along its own curve. Turn it, and wind the sampling down until the crossings go faceted.

```
cargo run --release --example load
```

![Seventeen hundred white cubes standing in a grid against black, their rows running away from the middle of the picture, with a readout over them giving the work in milliseconds, the time between frames, and the draw and triangle counts](https://raw.githubusercontent.com/jvalol/blitzkit/main/media/load.png)

Turn the dials and watch what a frame costs. Sixty four thousand cubes as one mesh is four draw calls; the same sixty four thousand as their own meshes is a hundred and ninety two thousand.

```
cargo run --release --example cubes
cargo run --release --example rolling
cargo run --release --example stacking
cargo run --release --example sierpinski
cargo run --release --example menger
cargo run --release --example hilbert
cargo run --release --example ripple
```

## License

MIT or Apache-2.0, whichever suits you. Everything under this
folder is its own repo and says the same.
