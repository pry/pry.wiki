# Hooks API

<a name="Back_to_top"></a>
### Quick Menu:

* <a href="#Hooks_built_in_hooks">Built-in Hooks</a>
  * <a href="#Hooks_life_cycle_hooks">Life-cycle Hooks</a>
    * <a href="#Hooks_when_started_hook">:when_started Hook</a>
  * <a href="#Hooks_repl_hooks">REPL Hooks</a>
    * <a href="#Hooks_before_session_hook">:before_session Hook</a>
    * <a href="#Hooks_after_read_hook">:after_read Hook</a>
    * <a href="#Hooks_before_eval_hook">:before_eval Hook</a>
    * <a href="#Hooks_after_eval_hook">:after_eval Hook</a>
    * <a href="#Hooks_after_session_hook">:after_session Hook</a>
  * <a href="#Hooks_index_of_built_in_hooks">Index of Built-in Hooks</a>

[Back to Main Menu](https://github.com/pry/pry/wiki)

### Overview

As another means of integrating with Pry, Pry offers a number of built-in event
hooks that can be used to register behavior after each Pry instance is
initialized or at various points in the Pry read-eval-print loop (REPL).

<a name="Hooks_built_in_hooks"></a>
### Built-in Hooks

The built-in hooks that make up Pry's hooks API fall into two categories,
[life-cycle hooks](#Hooks_life_cycle_hooks) and [REPL hooks](#Hooks_repl_hooks).

<a name="Hooks_life_cycle_hooks"></a>
#### Life-cycle hooks

There is presently only one life-cycle hook:
[`:when_started`](#Hooks_when_started_hook).

<a name="Hooks_when_started_hook"></a>
##### The `:when_started` Hook

The `:when_started` hook allows arbitrary code to be executed whenever a new Pry
instance is initialized. In a sense, the `:when_started` hook can be thought of
as a post-initialization hook allowing plugins to extend the `Pry#initialize`
method with additional logic and behavior.

The arguments given to `:when_started` callbacks are: the target of the new Pry
instance (E.g. the `binding` in `binding.pry`); the Hash of options given to the
Pry instance at initialization; and finally, the new Pry instance.

`:when_started` should be used by plugins that are interested in the original
target object, plugins that are interested in the options given to the Pry
instance or, plugins that wish to take action on a Pry instance immediately
after initialization.

<a href="#Back_to_top">Back to top</a>

<a name="Hooks_repl_hooks"></a>
#### REPL hooks

As one might expect of a REPL, the majority of Pry's hooks hook into Pry's
read-eval-print loop. Pry has five REPL hooks. In order of when they tend to
occur they are: [`:before_session`](#Hooks_before_session_hook),
[`:after_read`](#Hooks_after_read_hook),
[`:before_eval`](#Hooks_before_eval_hook),
[`:after_eval`](#Hooks_after_eval_hook), and
[`:after_session`](#Hooks_after_session_hook).

<a name="Hooks_before_session_hook"></a>
##### The `:before_session` Hook

The `:before_session` hook fires after each REPL session starts.

The arguments given to `:before_session` handlers are: The output object, the
current binding, and the Pry instance.

<a name="Hooks_after_read_hook"></a>
##### The `:after_read` Hook

The `:after_read` hook fires after each line of input is read.

The arguments given to `:after_read` handlers are: The input string and the Pry
instance.

<a name="Hooks_before_eval_hook"></a>
##### The `:before_eval` Hook

The `:before_eval` hook fires before each input statement is evaluated.

The arguments given to `:before_eval` handlers are: The code to be evaluated and
the Pry instance.

<a name="Hooks_after_eval_hook"></a>
##### The `:after_eval` Hook

The `:after_eval` hook fires after each input statement is evaluated.

The arguments given to `:after_eval` handlers are: The result of the evaluation
and the Pry instance.

<a name="Hooks_after_session_hook"></a>
##### The `:after_session` Hook

The `:after_session` hook fires after each REPL session.

The arguments given to `:after_session` handlers are: The output object, the
current binding, and the Pry instance.

<a href="#Back_to_top">Back to top</a>

<a name="Hooks_index_of_built_in_hooks"></a>
#### Index of Built-in Hooks

Hook                                            | Family     | When invoked                             | Arguments
----------------------------------------------- | ---------- | ---------------------------------------- | -----------
[`:when_started`](#Hooks_when_started_hook)     | life-cycle | After `Pry#initialize`                   | The target object, the options Hash, and the new Pry instance
[`:before_session`](#Hooks_before_session_hook) | REPL       | Before each REPL session starts          | The output object, the current binding, and the Pry instance
[`:after_read`](#Hooks_after_read_hook)         | REPL       | After each line of input is read         | The input String and the Pry instance
[`:before_eval`](#Hooks_before_eval_hook)       | REPL       | Before each input statement is evaluated | The code to be evaluated and the Pry instance
[`:after_eval`](#Hooks_after_eval_hook)         | REPL       | After each input statement is evaluated  | The result of the evaluation and the Pry instance
[`:after_session`](#Hooks_after_session_hook)   | REPL       | After each REPL session                  | The output object, the current binding, and the Pry instance

<a href="#Back_to_top">Back to top</a>
