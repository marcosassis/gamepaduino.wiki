## history

### manete de SNES ok

> tests realized with killer instinct on ZSNES (and also Project64, both killers instincts hehe), working great, the same way than with N64 controller: simplest(naïve) implementation
> 
> example added, soon on wiki too (N64 is already available!)
> 
> [[1]](https://github.com/marcosassis/gamepaduino/commit/b6fd9e484cafaaf3299a4d3ae59b31a9a8d6e0fc)


### highly optimized SNES_multiplayer class

> now we're really talking SNES console language, as we read multiple controller using the same line *and signals* for clock and latch, and reading each bit of all controllers at the same time (and only then clocking controller line)
> 
> SNES controller protocol is not costly for arduino. but with naive implementation of multiplayer (read one after other in a for) on the SNES it caused controllers to be latched N times for each reading cycle (N = number of controllers), since all controllers share the same latch and clock line
> 
> (with 4 controllers (and my initial midi interface draft), we notice some delay. now i don't have the 4 controllers anymore, i have only 2)
> 
> first gametest with 2 controllers on ZSNES was perfect. the reading rate of this example must be way faster than original console. i intend to measure these times on future, so i added a humble stopwatch class.
> 
> [[2]](https://github.com/marcosassis/gamepaduino/commit/d009ea4a99273aa152f0e2d9bf24637fed567082)
