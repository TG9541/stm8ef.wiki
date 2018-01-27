# Frequently Asked Questions

## Why do my NVM definitions disappear after a reset?

After defining words in `NVM` mode you need to conclude with `RAM`. Otherwise the values of the core variables `CONTEXT` and `LAST` won't be saved to Flash memory (see [issue #153](https://github.com/TG9541/stm8ef/issues/153) for detail).

## Why doesn't my STM8 eForth binary contain the eForth words I expect?

Don't worry, the words are still there. In order to save memory space only a subset of the original STM8EF words linked. The unlinked words can be accessed with the definitions in `out/<BOARD>/target`, which is very easy to do when you use e4thcom or codeload.py. It's also possible to build targets with more, less, or all words linked to the dictionary (see [here](https://github.com/TG9541/stm8ef/blob/master/inc/defconf.inc) for a complete list of words, and [here](https://github.com/TG9541/stm8ef/blob/master/inc/linkopts.inc) for an example configuration). Please refer to [issue #152](https://github.com/TG9541/stm8ef/issues/152) for a detailed discussion.

## How do I Propose a New Entry for the FAQ?

That's simple: just raise an [issue](https://github.com/TG9541/stm8ef/issues) and ask your question.