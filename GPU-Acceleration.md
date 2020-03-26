# Source Programs on the GPU

**Note: This page is still a work in progress!**

This page outlines the current work done to write source programs that can be accelerated using a GPU. The documentation will cover the techniques employed to do GPU acceleration and the language syntax to allow this form of acceleration.

Try it out here: https://source-gpu.herokuapp.com/ <br/>
Source Code: https://github.com/rrtheonlyone/js-slang/tree/add-gpu

## Graphical Processing Unit (GPU) to perform arbitrary computation

Essentially, the GPUs of the early 2000s were designed to produce a color for every pixel on the screen using programmable arithmetic units known as pixel shaders. In general, a pixel shader uses its (x,y) position on the screen as well as some additional information to combine various inputs in computing a final color. The additional information could be input colors, texture coordinates, or other attributes that would be passed to the shader when it ran. But because the arithmetic being performed on the input colors and textures was completely controlled by the programmer, researchers observed that these input “colors” could actually be any data.

So if the inputs were actually numerical data signifying something other than color, programmers could then program the pixel shaders to perform arbitrary computations on this data. The results would be handed back to the GPU as the final pixel “color,” although the colors would simply be the result of whatever computations the programmer had instructed the GPU to perform on their inputs. This data could be read back by the researchers, and the GPU would never be the wiser. In essence, the GPU was being tricked into performing nonrendering tasks by making those tasks appear as if they were a standard rendering. This trickery was very clever but also very convoluted.

_Ref: "Cuda by Example, An introduction to General-Purpose GPU programming", chapter 1, 1.3.2_

## The GPU.js library => javascript to WebGL/...

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer commodo molestie mollis. Pellentesque ornare mi ipsum, eu sollicitudin erat finibus vel. Cras nec ex ultrices, feugiat eros id, tempus erat. Maecenas ac sollicitudin leo, vel blandit ante. Aenean nec augue non justo varius commodo eget in velit. Etiam sem lacus, ultricies a odio ut, congue semper justo. In lacus arcu, feugiat vitae congue eu, faucibus at ipsum. Ut vehicula ligula vitae urna ultrices bibendum. Nam risus risus, ornare volutpat neque eu, cursus malesuada sapien. Duis tincidunt id metus at venenatis. Vivamus a elementum orci. Ut feugiat fringilla congue. Duis ac tincidunt libero. Curabitur laoreet nunc augue, eget vehicula sapien dapibus quis. Morbi vitae pellentesque diam.

## How are source programs going to take advantage of this?

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer commodo molestie mollis. Pellentesque ornare mi ipsum, eu sollicitudin erat finibus vel. Cras nec ex ultrices, feugiat eros id, tempus erat. Maecenas ac sollicitudin leo, vel blandit ante. Aenean nec augue non justo varius commodo eget in velit. Etiam sem lacus, ultricies a odio ut, congue semper justo. In lacus arcu, feugiat vitae congue eu, faucibus at ipsum. Ut vehicula ligula vitae urna ultrices bibendum. Nam risus risus, ornare volutpat neque eu, cursus malesuada sapien. Duis tincidunt id metus at venenatis. Vivamus a elementum orci. Ut feugiat fringilla congue. Duis ac tincidunt libero. Curabitur laoreet nunc augue, eget vehicula sapien dapibus quis. Morbi vitae pellentesque diam.


## Iteration 1