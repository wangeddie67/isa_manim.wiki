This section guides users to describe the behavior of ISA.

# Selecting scene

**isa_manim** provides two kinds of scenes for ISA:

- `isa_manim.SingleIsaScene` is used to describe one single piece of ISA behavior in one animation.
- `isa_manim.MultiIsaScene` is used to describe multi piece of ISA behavior in one animation.

Scenes provides following functions:
- Title, subtitle, and auto-scalable scene placement.
- Start and end section of ISA behavior.
- Auto-placement of ISA objects.
- Auto-ordering of ISA animation.

The difference between `SingleIsaScene` and `MultiIsaScene` is that `SingleIsaScene` only provides one title while `MultiIsaScene` provides both one title and one subtitle. Moreover, `SingleIsaScene` provides more area of animation than `MultiIsaScene`.

`SingleIsaScene` and `MultiIsaScene` can be used as other Scene provided by Manim.

ISA behavior is described in function `self.construct_isa_flow` because `self.construct` has been overwritten by **isa_manim**.

```python
class Isa(SingleIsaScene):

    def construct_isa_flow(self):
        ...
```

## Draw title

`draw_title` draws title in `SingleIsaScene` and `MultiIsaScene`. Title is shown at the beginning of the entire animation, without any animation. `draw_title` can only be called once.

```python
class Isa(SingleIsaScene):

    def construct_isa_flow(self):
        self.draw_title("Instruction Name")
```

## Start new piece of ISA behavior

This subsection does not apply to `SingleIsaScene`.

One animation based on `MultiIsaScene` describes the behavior of more than one piece of animation. Hence, it is necessary to clean the scene and change subtitle.

`start_section` starts one new piece of ISA behavior by fading in subtitle into scene. Meanwhile, the placement map and color map are clear so that the new piece of ISA behavior starts on one clean scene. 

```python
class Isa(SingleIsaScene):

    def construct_isa_flow(self):
        self.draw_title("Instruction Name")
        self.start_section("Variant Name")
```

## End piece of ISA behavior

`end_section` ends current piece of ISA behavior. Animations between two calls of `end_section` are collected into one section and ordered by algorithm. 

`end_section` implies several effects on animation:

- First, `end_section` will add one wait at the end of one animation section. The duration of wait can be configured by option `wait` of `end_section`.
- Second, `end_section` will fade out all left objects which is added by [instruction behavior animation](#Instruction-behavior-animation) in scenes. If one object is added into scene by `self.add`, the object is not faded out by `end_section`. `end_section` with option `fade_out` of False does not fade out any object.
- Third, `end_section` will zoom the scene to cover all objects in the scene.

`end_section` is used to control the order of animations. The animation after `end_section` must perform after all the animation before such `end_section`. To switch pieces of ISA behavior, `end_section` and `start_section` must be both applied.


```python
class Isa(SingleIsaScene):

    def construct_isa_flow(self):
        self.draw_title("Instruction Name")
        self.start_section("Variant Name 1")
        ...
        self.end_section()
        self.start_section("Variant Name 2")
        ...
        self.end_section()
```

# Instruction behavior animation

The major goad of **isa_manim** is to hide the detail of animation and objects, so that users can describe the ISA behavior as they are working on data value instead of animation objects.

## Declare register

Following APIs declare registers in scene.

```python
# Declare scalar register.
def decl_scalar(self, text, width, **kwargs):

# Declare one single vector register.
def decl_vector(self, text, width, elements, **kwargs):

# Declare multiple vector registers.
def decl_vector_group(self, text_list, width, elements, **kwargs):

# Declare 2D vector registers.
def decl_2d_vector(self, text, nreg, width, elements, **kwargs):
```

- `text` and `text_list` means name of one register or a list of registers.
- `width` specifies the width of register in bit.
- `nreg` specifies the number of registers or the row of 2D register.
- `elements` specifies the number of elements in one register.

All APIs return one object presents the register. `decl_scalar` and `decl_scalar` return a 1D vector object while `decl_vector_group` and `decl_2d_vector` return a 2D register object.

### Concatenate register

Following API concatenates multiple registers into one register.

```python
def concat_vector(self, vector_list, text, **kwargs):
```

- `vector_list` provides a list of source registers.

Such API return one object presents the destination register. 

### Convert counter-based predicate to mask-based predicate

Following API convert counter-based predicate register to mask-based predicate register, which is applied to Armv9 AArch64.

```python
def counter_to_predicate(self, png_obj, text, width, elements, **kwargs):
```

- `png_obj` provides the source registers.
- `text` means name of the destination register.
- `width` specifies the width of the destination register in bit.
- `elements` specifies the number of elements in the destination register.

Such API return one object presents the destination register. 

## Read/assign register

Following API read one element from register:

```python
def read_elem(self, vector, size, reg_idx, index, **kwargs):
```

`read_elem` reads one element of `size` bit at the element specified by `index` from the register specified by `reg_idx` of `vector`. This API returns one element.

Following API move one element to one element in register:

```python
def move_elem(self, elem, vector, size, reg_idx, index, **kwargs):
```

`move_elem` writes one element `elem` of `size` bit at the element specified by `index` from the register specified by `reg_idx` of `vector`. This API has no return value.

### Convert value

Following API convert element:

```python
def data_convert(self, elem, size, index, **kwargs):
```

`data_convert` convert the exist element `elem` to another element of `size` bit at the element specified by `index` of `elem`. This API returns one new element.

## Function call

Following API cause one function, which could be operators, primitives or functions.

```python
def function_call(self, func, args, res_size, isa_hash, **kwargs):
```

- `func` provides the name of function.
- `args` provides the arguments of this function call.
- `res_size` provides the width of result in bit.

This API returns one element as return value of function.

## Memory access

Following APIs emulate the access to memory.

```python
# read memory
def read_memory(self, addr, size, **kwargs):

# write memory
def write_memory(self, addr, data, **kwargs):
```

`read_memory` reads data of `size` bit since address `addr`, returns one element presents read data. `write_memory` writes data of `size` bit to address `addr`.

# Examples

See [Examples](Examples) for the combination of APIs.

# Advanced topic

- Control reuse of objects
- Control color of objects
- Value along with elements



