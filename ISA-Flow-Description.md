This section guides users to describe the behavior of ISA.

# Selecting scene

**isa_manim** provides two kinds of scenes for ISA:

- `isa_manim.SingleIsaScene` is used to describe one single piece of ISA behavior in one animation.
- `isa_manim.MultiIsaScene` is used to describe multi piece of ISA behavior in one animation.

The difference between `SingleIsaScene` and `MultiIsaScene` is that `SingleIsaScene` only provides one title while `MultiIsaScene` provides both one title and one subtitle. Moreover, `SingleIsaScene` provides more area of animation than `MultiIsaScene`.

`SingleIsaScene` and `MultiIsaScene` can be used as other Scene provided by Manim.

ISA behavior is described in function `self.construct_isa_flow` because `self.construct` has been overwritten by **isa_manim**.

```
class Isa(SingleIsaScene):

    def construct_isa_flow(self):
        ...
```

## Draw title

`draw_title` draws title in `SingleIsaScene` and `MultiIsaScene`. Title is shown at the beginning of the entire animation, without any animation. `draw_title` can only be called once.

```
class Isa(SingleIsaScene):

    def construct_isa_flow(self):
        self.draw_title("Instruction Name")
```

## Start ISA flow

This subsection does not apply to `SingleIsaScene`.

One animation based on `MultiIsaScene` describes the behavior of more than one piece of animation. Hence, it is necessary to clean the scene and change subtitle.

`start_section` starts one new piece of ISA behavior by fading in subtitle into scene. Meanwhile, the placement map and color map are clear so that the new piece of ISA behavior starts on one clean scene. 

```
class Isa(SingleIsaScene):

    def construct_isa_flow(self):
        self.draw_title("Instruction Name")
        self.start_section("Variant Name")
```

`end_section` ends current piece of ISA behavior. 
