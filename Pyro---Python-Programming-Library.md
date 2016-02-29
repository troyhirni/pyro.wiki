The pyro project is a python programming library built on a significant reorganization of code from the [aimy](http://aimy.sourceforge.net/) project, previously developed on sourceforge.net. The plan is to reorganize and optimize [the aimy project code](https://sourceforge.net/projects/aimy/), allowing (the code, as presented in pyro) to be potentially useful as the base for _any_ long-running, self-analyzing software - but specifically, for the next version of aimy. That is to say, once pyro reaches a sufficient level of stability and usability, the aimy project development will continue here on github in a separate project based on pyro. The development of pyro will also continue separately. Any updates to pyro will (sooner or later) be reflected in aimy, and any needs discovered in the development of aimy will help determine the course of pyro's development.

## First Steps
The first task is to carefully document and debug certain modules (starting with base.__init__) from the [pyrox](https://github.com/troyhirni/pyrox/wiki) project as they're imported to pyro. Not everything that's in pyrox will be imported to pyro - much of it is currently either unreliable, too slow, or likely to change significantly.

## Notes
Here are some notes that might be relevant even at this early stage of development:
* Version specifications will consist of three dot-separated integers that **may** exceed the value 9. The format is major.minor.dev; For example: assuming no major or minor release, the tenth development release will be version 0.0.10
* Development in pyrox will continue at least for a while, and may result in significant changes to pyro while pyro's development version remains 0.0.x
* The content of this page is transitory, reflecting the initial state of things. Current content will be moved or removed once the project gets going, to be replaced with a more "homey" home page for the pyro project.

